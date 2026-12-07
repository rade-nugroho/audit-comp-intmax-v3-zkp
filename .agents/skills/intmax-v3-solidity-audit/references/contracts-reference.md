# Detailed Contract Reference (`contracts/src/`)

## 1. `IPinnedMleVerifierV2.sol`
- Interface:
  - `allowedChainId() external view returns (uint256)`
  - `core() external view returns (address)`
  - `verifyCompactPublicInputs(bytes calldata compactProof) external view returns (uint256[] memory)`
  - `fraudVerdictCompact(bytes calldata compactProof, bytes32 expectedPiHash) external view returns (uint8)`
- All parent contracts validate both adapter and `core()` have `code.length != 0` and `allowedChainId() == block.chainid`.

## 2. `SafeERC20.sol`
- `IERC20`: `transfer`, `transferFrom`, `balanceOf` only.
- `SafeERC20Lib`: `safeTransfer`, `safeTransferFrom`.
- Return check: `!ok || !(ret.length == 0 || (ret.length >= 32 && abi.decode(ret, (bool))))` -> `revert TokenCallFailed()`.
- Security obligations on callers: reentrancy guard, `code.length != 0` at token registration, and `balanceOf`-delta check for fee-on-transfer/rebasing rejection.

## 3. `BlobKZGVerifier.sol` (`BlobKZGVerifierExt`)
- Constants:
  - `FIELD_ELEMENTS_PER_BLOB = 4096`, `PAYLOAD_BYTES_PER_FIELD_ELEMENT = 31`
  - `ONE_BLOB_CAPACITY = 4095 * 31`, `TWO_BLOB_CAPACITY = 8191 * 31`
  - `POINT_EVALUATION_GAS = 50_000` (never forwards `gas()` to precompile `0x0a`)
  - Domains: `PROOF_DA_DOMAIN = keccak256("INTMAX3_PROOF_DA_V3")`, `PROOF_ATTESTATION_DOMAIN = keccak256("INTMAX3_PROOF_ATTESTATION_V1")`
- Encoding: Alloy `SimpleCoder` — blob 0 FE 0 is `0x00 || uint64_be(proofBytes.length) || 23 zero bytes` (`shl(184, proofBytes.length)`); subsequent FEs are `0x00 || 31 payload bytes`.
- Evaluation: Fiat-Shamir `z = sha256(FSBLOBVERIFY_V1_ || uint128_be(4096) || blob || commitment) % BLS_MODULUS`; barycentric evaluation over 4096 bit-reversal-ordered roots using single batch-inversion `_modexp`.
- Attestation journal: `attestProofData(rollup, submissionId, proofBytes, sidecars)` staticcalls `rollup.getSubmission(submissionId)`, verifies KZG & commitment match, stores `_attestedProofData[keccak256(abi.encode(rollup, submissionId, submissionCommitment))] = keccak256(abi.encode(PROOF_ATTESTATION_DOMAIN, keccak256(proofBytes), proofBytes.length))`.

## 4. `IntmaxRollup.sol`
- Key Roles & Guards:
  - `deploymentChainId` checked via `releaseRuntime` modifier.
  - `blockProducerAdmin` & deployer manage `setBlockProducer`. Unpinned `postBlockAndSubmit` allowed only on chain `31337`; production uses `postBlockAndSubmitGuarded`.
  - `setKzgVerifier` is set-once.
  - `registerToken(tokenIndex, token)` is set-once, `tokenIndex != 0`, `token.code.length != 0`.
  - `registerSettlementManager(manager)` binds real managers to set-once `_channelExitMaterializer` (only installable when `totalEscrowed == 0 && registeredTokenCount == 0`).
- Block Posting & Finalization:
  - `_postBlock` updates `blockHashChainAt`, calls `materializer.recordPost(channelId, blockNumber)`, charges bond (`baseStake + postStake * unfinalized`).
  - `finalize(submissionId, stateRoot, validityPIs, compactProof)` checks existence, unfinalized status, `stateRoot == sub.stateRoot`, `validityPIs.finalBlockNumber == _batchMetadata[submissionId].endBlockNumber`, KZG attestation, and `this.fullVerify(...)` (7 checks). Emits `FinalizeRejected(id, selector)` and returns `false` on rejection.
- Fraud Proofs:
  - `fraudProof` forbids targeting `meta.startBlockNumber <= latestFinalizedBlockNumber`.
  - Timeout removal after `FINALIZE_DEADLINE_BLOCKS` (3600 Eth blocks) with empty `proofBytes` forfeits nothing; proven invalid proof forfeits bond. Truncates target and all subsequent submissions and calls `materializer.rollbackPost` in descending block order.
- Escrow & Withdrawals:
  - `deposit` checks exact `msg.value` (ETH) or exact `balanceOf` delta (ERC-20).
  - `withdrawNative` / `withdrawERC20` verify withdrawal MLE proof, fold `Withdrawal[]` leaves, check/set nullifiers, and credit `pendingWithdrawals` / `pendingTokenWithdrawals`.
  - `creditChannelExit(manager, tokenIndex, amount)` callable only by `_channelExitMaterializer`; debits `totalEscrowed` / `escrowedByToken` and credits pull-payment balances.
  - `withdraw(amount)` / `withdrawToken(tokenIndex, amount)` execute pull payouts with `nonReentrant`.

## 5. `ChannelSettlementVerifier.sol`
- Domains:
  - `CLOSE_STATE_ID_DOMAIN = 0x494d4353` (`"IMCS"`)
  - `CLOSE_MEMBER_SET_DOMAIN = 0x494d434d` (`"IMCM"`)
  - `TOKEN_FUNDS_DIGEST_DOMAIN = 0x494d5446` (`"IMTF"`)
- Four distinct pinned adapters (no shared adapter or core across slots):
  1. **Close (`CLOSE_PI_LEN = 103`)**:
     - `[0]` channelId, `[1..2]` closeNonce, `[3..4]` finalEpoch, `[5..6]` finalSmallBlockNumber, `[7..8]` closeFreezeNonce, `[9..16]` finalChannelStateDigest, `[17..24]` finalBalanceStateH1, `[25..32]` channelFundAmounts[0], `[33..40]` channelFundIntmaxStateRoot, `[41..48]` burnTxHash, `[49..56]` closeWithdrawalDigest, `[57..64]` closeIntentDigest (recomputed `IMCS`), `[65..66]` snapshotMediumBlockNumber, `[67..68]` finalStateVersion, `[69..76]` finalSettledTxChain, `[77..84]` finalSettledTxAccumulatorRoot, `[85..92]` memberSetCommitment, `[93]` memberCount (STRICT), `[94]` delegateCount (`>= fields.minDelegateCount`, `< 2**32`), `[95..102]` tokenFundsDigest (recomputed `IMTF` over fixed 92-word preimage).
  2. **Withdrawal Claim (`WITHDRAWAL_CLAIM_PI_LEN = 50`)**:
     - `[0..7]` closeIntentDigest, `[8]` channelId, `[9..16]` finalBalanceStateH1, `[17..24]` memberPkG, `[25..29]` recipient (5 u32 limbs), `[30..37]` userAmountDigest, `[38..45]` withdrawalNullifier, `[46..47]` amount, `[48]` tokenSlot, `[49]` tokenIndex.
  3. **Post-Close Claim (`POST_CLOSE_CLAIM_PI_LEN = 58`)**:
     - `[0..7]` closeIntentDigest, `[8]` receiverChannelId, `[9..16]` incomingTxHash, `[17..24]` receiverPkG, `[25..29]` recipient, `[30..37]` sharedNativeNullifier, `[38..39]` amount, `[40..47]` finalBalanceStateH1, `[48..55]` finalSettledTxAccumulatorRoot, `[56]` tokenIndex, `[57]` statementVersion (`== 2`).
  4. **Cancel Close (`CANCEL_CLOSE_PI_LEN = 29`)**:
     - `[0]` channelId, `[1..8]` closeIntentDigest, `[9..16]` memberSetCommitment (Manager-injected registered set), `[17..18]` closeFinalStateVersion, `[19..20]` revivedStateVersion, `[21..28]` revivedChannelStateDigest.

## 6. `ChannelSettlementManager.sol`
- Constants: `CHALLENGE_PERIOD_SECS_FLOOR = 86_400` (enforced on non-31337 chains), `MAX_MEMBER_COUNT = 8`, `MIN_MEMBER_COUNT = 2`, `MAX_PARTICIPANT_COUNT = 2^20`, `MAX_CHANNEL_TOKENS = 10`.
- Lifecycle:
  1. `requestClose` (cosigner) or `requestCloseAsParticipant` (20-level Merkle proof against immutable participant root): checks expected `(currentCloseFreezeNonce, highestCancelledRevivedStateVersion)`, transitions `Active -> ClosePending`, increments `closeRequestGeneration` & `currentCloseFreezeNonce`, calls `materializer.freezeFromManager`.
  2. `submitCloseIntent`: verifies close proof via constructor-pinned `closeMleVerifier` + `verifier.bindCloseIntentPublicInputs` + `materializer.requireSignedHeadBacking`. First intent requires `GRACE_BEFORE_PROCESS_SECS` elapsed and sets `closeChallengeHorizon = now + 2 * challengePeriod`. Replacements require `_isNewer` and respect `absoluteEnd = closeChallengeHorizon + minResponse`.
  3. `cancelClose`: verifies 29-limb cancel proof with registered `memberSetCommitment`, enforces monotone `highestCancelledRevivedStateVersion`, restores `currentCloseFreezeNonce` & `Active` status, calls `materializer.unfreezeFromManager`.
  4. `finalizeCloseGuarded(expectedDigest, expectedGen)`: requires `block.timestamp > pendingClose.challengeDeadline`, snapshots finalized state, per-token caps (`finalizedChannelFundAmount[baseToken]`), and `finalizedTokenFundsDigest`, sets `Closed`.
  5. Claims: `submitWithdrawalClaim`, `submitPostCloseClaim`, and materializer-only `creditLateIncoming` all accrue into `withdrawalCredits[tokenIndex][recipient]` bounded by `totalWithdrawn[t] <= finalizedChannelFundAmount[t] + lateIncomingFundAmount[t]` with CEI nullifier sets.
  6. Payouts: `pullChannelFunds` / `pullChannelTokenFunds(t)` pull from Rollup into Manager; `claimWithdrawalCredit(nullifier)` pays out to recipient.

## 7. `CloseFundingMaterializer.sol`
- Three constructor-pinned adapters: `backingMleVerifier` (35 limbs), `lateIncomingMleVerifier` (59 limbs), `lateDepositMleVerifier` (49 limbs).
- Domains: `BACKING_STATEMENT_DOMAIN = "IMBA"`, `BACKING_PROOF_DOMAIN = "IMBP"`, `TOKEN_FUNDS_DIGEST_DOMAIN = "IMTF"`.
- `bindManager`: Rollup-only; requires `rollup.blockNumber() == rollup.latestFinalizedBlockNumber()`, sets `lastPostedBlock[channelId] = rollup.blockNumber()`.
- `attestSignedHeadBacking`: verifies 35-limb `CloseAssetBacking` proof, records max `processedSendBlockNumber + 1` per statement key and `attestedBackingProof[proofId]`.
- `materializeSignedHead`: verifies proof + attestation + match against Manager's `finalizedSettledTxChain` and `finalizedTokenFundsDigest`, checks `anchorBlockNumber <= latestFinalizedBlockNumber` and `lastPostedBlock[channelId] <= processedSendBlockNumber`, recomputes `IMTF` locally over Manager's reported `(registry, tokenCount, amounts)`, sets `materializedChannelExit[channelId]`, credits Rollup escrow via `rollup.creditChannelExit`, and initializes shared late-lane cursor (`lateBalanceStateCommitment`, `lateBalanceAnchorBlock`).
- `claimLateIncoming` (59 limbs, `pi[58] == 1`): advances shared late cursor & `lateReceiveNullifierUsed`, credits Rollup escrow to Manager, calls `manager.creditLateIncoming`.
- `claimLateDeposit` (49 limbs, `pi[48] == 1`): advances shared late cursor & `lateReceiveNullifierUsed`, refunds depositor directly on Rollup via `rollup.creditChannelExit(depositor, tokenIndex, amount)`.
