# Coverage — Solidity settlement accounting

**Area claimed:** fund movement and accounting between `ChannelSettlementManager`,
`CloseFundingMaterializer` and `IntmaxRollup`: per-token caps, late lanes, pull/claim ordering,
nullifier accounting, and the escrow ceiling. The close *state-machine timing* is treated only where it
gates an accounting effect.

**Files:** `contracts/src/ChannelSettlementManager.sol`, `contracts/src/CloseFundingMaterializer.sol`,
`contracts/src/IntmaxRollup.sol` (escrow and pull paths).

**Toolchain:** Forge 1.5.1 via `bash ../.agents/bin/forge-pinned` (wrapper found the pinned binary, no
fallback warning). Active user Foundry restored to 1.8.4.

**Suite evidence:**
```
$ cd contracts && bash ../.agents/bin/forge-pinned test --match-path test/ChannelSettlementAdversarial.t.sol
Ran 10 tests ... Suite result: ok. 10 passed; 0 failed; 0 skipped
```

## Entries

### 1. `_accrueWithdrawal` — `ChannelSettlementManager.sol:1663-1671`
Checks: nullifier unused; `totalWithdrawn + amount <= finalizedChannelFundAmount + lateIncomingFundAmount`;
sets nullifier, aggregate credit, and one `withdrawalPayouts[nullifier]` record.
**Dismissed.** The cap is the only mint point and both components are proof-bound (`finalize` TFD /
materializer-verified late proof). A nullifier maps to exactly one payout record, so no second record can
be minted for the same key.

### 2. Nullifier namespaces — `:1597`, `:1642`, `:1648`, `:1614`
Checks: `submitWithdrawalClaim` tests only `usedWithdrawalNullifiers`; `submitPostCloseClaim` tests both
arrays, then sets `usedSharedNativeNullifiers`, then `_accrueWithdrawal` sets `usedWithdrawalNullifiers`.
**Dismissed.** Both orders close: a withdrawal nullifier first is seen by the post-close check; a
post-close nullifier first is seen by the withdrawal check. Domains differ (`IMW2` vs derived `IMCK`), so
no cross-domain collision either.

### 3. `_pullChannelFunds` — `:1706-1738`
Checks: Closed status; token registered on the rollup; `received < cap`; materialization latch equals the
finalized digest; pulls exactly `cap - received`; requires the measured balance delta to equal `expected`;
then sets `receivedChannelFunds = cap`.
**Dismissed.** Exact-amount selection keeps unrelated recipient-wide credits in the Rollup ledger
(`test_exactPull_leavesUnrelatedSurplusInRollupLedger`). A fee-skimming token reverts the pull atomically.

### 4. `claimWithdrawalCredit` — `:1744-1782`
Checks: payout exists; caller is `payout.recipient`; `amount <= withdrawalCredits`; `totalCreditedOut +
amount <= receivedChannelFunds`; CEI delete/decrement before transfer; ERC-20 payout delta equality.
**Dismissed.** Payouts cannot exceed funds actually pulled. Aggregate credit cannot select or merge
payouts because the record is keyed by nullifier.

### 5. `_finalizeClose` — `:1494-1560`
Checks: single lifetime (status becomes `Closed`, `pendingClose` deleted); per-base-token cap built with
`+=`; TFD recomputed from the pending vectors; deadline strictly passed.
**Dismissed.** `+=` is safe because it runs at most once from zero. Duplicate base-token slots would
aggregate to the correct sum, and the circuit's registry injectivity makes them unreachable anyway.

### 6. `creditLateIncoming` — `:1656-1661`
Checks: caller is the bound materializer; `Closed`; extends `lateIncomingFundAmount` then accrues.
**Dismissed.** Caller is the contract that already verified the receive proof and credited the Rollup
escrow in the same transaction, so cap growth and escrow growth are atomic.

### 7. Escrow ceilings — `IntmaxRollup.sol:862-881`, `:1835`, `:1868`
Checks: `creditChannelExit` is materializer-only; `_creditNativeEscrow` and `_creditTokenEscrow` both
decrement the global / per-token ceiling before crediting the pull ledger; Solidity 0.8 underflow reverts.
**Dismissed.** `withdrawNative` and a channel exit draw from the same ceiling, so the sum of all
assignments cannot exceed real deposits. Cross-channel theft by over-release is unreachable.

### 8. Late lanes — `CloseFundingMaterializer.sol:482-573`
Checks: manager bound and `Closed`; materialized digest present; PI length and `v == 1`; limb
canonicality; `channelId`, close id, H1, previous-cursor, finalized ext root, anchor window
(`anchor <= latestFinalized`); nullifier unused; recipient/token/amount non-zero; next != previous;
token registered (late incoming only); CEI cursor and nullifier writes before the two external calls.
**Dismissed for double-credit.** Both lanes read `lateBalanceStateCommitment` as `prev` and write `next`,
so two proofs built on the same state cannot both apply. A stale branch fails the `prev` check. The
shared cursor means one lane can block the other (KI-02 stall), which is a known issue, not a finding.

### 9. Post/freeze journal — `CloseFundingMaterializer.sol:303-381`
Checks: `bindManager` requires a real Manager bound to this rollup and materializer, one manager per
channel, and a **globally finalized head** (`blockNumber == latestFinalizedBlockNumber`), seeding
`lastPostedBlock` to that head. `freezeFromManager` requires bound manager, not exited, not already
frozen, matching generation, `ClosePending`. `unfreezeFromManager` requires bound, frozen, matching
generation, not exited. `recordPost` silently skips unbound channels, reverts when frozen or exited, and
pushes a per-channel predecessor. `rollbackPost` requires the top of the stack and pops it.
**Dismissed.** Binding at a finalized head means every pending block is above the floor, and blocks
posted while unbound left `_postedChannel == 0`, so a later rollback of those returns instead of
reverting. No path lets a burn post after a freeze or a close settle a post-freeze burn.

### 10. `_materialize` credit loop — `CloseFundingMaterializer.sol:625-647`
Checks: token count in 1..10; duplicate base-token rejection; `amounts[i]` read from the Manager's
aggregate cap; `_tokenFundsDigest(registry, tokenCount, amounts)` must equal the **verified** backing
digest; latch set before the credit loop; zero amounts skipped.
**Dismissed.** Because the registry is injective (duplicate check plus the circuit's own check), the
aggregate cap equals the per-slot amount, so the digest compares like for like. The latch precedes the
credits, so a partial failure reverts everything.

### 11. Backing PI validation — `CloseFundingMaterializer.sol:657-685`
Checks: 35 limbs; all limbs `< 2^32` except the two block numbers; `anchor < 2^63`;
`processedSend <= anchor`; channel matches the bound manager; backing root is a finalized state root;
anchor not above the latest finalized block.
**Dismissed.** The two u63 limbs are range-checked by the `processedSend <= anchor` comparison and the
`< 2^63` bound. The remaining fields are bridged to the signed head by `settledTxChain` and `tokenFundsDigest`.

### 12. Close PI layout, limb by limb — `ChannelSettlementVerifier.sol:356-394` vs `src/circuits/channel/close_pis.rs:121-147`
Compared all 103 limbs in order: `channelId`, `closeNonce` (hi,lo), `finalEpoch`, `finalSmallBlockNumber`,
`closeFreezeNonce`, `finalChannelStateDigest` (8), `finalBalanceStateH1` (8), `channelFundAmount` (8),
`channelFundIntmaxStateRoot` (8), `burnTxHash` (8), `closeWithdrawalDigest` (8), `closeIntentDigest` (8),
`snapshotMediumBlockNumber`, `finalStateVersion`, `finalSettledTxChain` (8),
`finalSettledTxAccumulatorRoot` (8), `memberSetCommitment` (8), `memberCount`, `delegateCount`,
`tokenFundsDigest` (8).
**Dismissed.** Field order and widths agree. `_putU64` is `(v >> 32, uint32(v))`, identical to
`split_u64` (`src/common/channel.rs:1833-1835`). `_putUint256` is 8 big-endian u32 words, matching
`U256::to_u64_vec`. `_closeIntentDigest` is `keccak(IMCS ‖ channelId ‖ finalChannelStateDigest ‖
closeFreezeNonce)` with `abi.encodePacked` emitting the u64 as two BE u32 words, identical to Rust
`close_state_id` (`channel.rs:606-620`). The contract recomputes the digest instead of trusting a caller
field, which is strictly stronger.

### 13. Late-lane PI layouts — `CloseFundingMaterializer.sol:490-573` vs `late_incoming_circuit.rs:41-70`, `late_deposit_circuit.rs:40-56`
Late incoming (59 limbs): channel 0, closeId 1..9, H1 9..17, prev 17..25, next 25..33, ext 33..41,
anchor 41, nullifier 42..50, recipient 50..55, token 55, amount 56..58, version 58. Late deposit
(49 limbs): channel 0, prev 1..9, next 9..17, ext 17..25, anchor 25, nullifier 26..34, depositor 34..39,
token 39, amount 40..48, version 48.
**Dismissed.** Offsets, widths, version constant and the "all limbs except the anchor are `< 2^32`"
rule agree with both Rust decoders. The contract's extra check that amount limbs 40..45 are zero matches
the Rust comment that the circuit does not constrain the upper amount limbs.

### 14. ERC-20 hook / rebase behaviour — four value boundaries
Checked: `IntmaxRollup.deposit` measures `balanceOf(this)` delta and reverts unless it equals `amount`
(`:1295-1302`); `withdrawToken` measures the recipient delta (`:1887-1891`); `claimWithdrawalCredit`
measures the recipient delta (`ChannelSettlementManager.sol:1776-1780`); `_pullChannelFunds` measures the
Manager delta (`:1731-1735`). Every one is behind `nonReentrant`.
**Dismissed.** A hook that inflates the delta mid-transfer fails the strict equality, and a skimmed
transfer fails it too, so fee-on-transfer, hook-skimming and rebasing tokens fail closed at all four
boundaries. The only residual is self-inflicted: a recipient contract that forwards tokens away inside
the transfer cannot claim (its own choice).

### 15. Late-lane behaviour evidence (mock proofs)
```
$ cd contracts && bash ../.agents/bin/forge-pinned test --match-path 'test/Late*.t.sol'
Ran 4 test suites in 1.58s: 48 tests passed, 0 failed, 0 skipped
```
Includes `test_lateDepositThenLateIncomingShareOneCursor`,
`test_lateIncomingThenLateDepositShareOneCursor`, `test_crossLaneNullifierReplayReverts`,
`test_escrowFailurePreservesCursorAndCanRetryExactProof`, `test_tokenRefundNeedsNoChannelTokenRegistryEntry`,
`test_lateFundsCannotExpandOrdinaryClaimBudget`, `test_rollupSurplusIsNotPulledAsExtraClaimCapacity`.
The competition's "no cross-lane real-proof tests" gap is therefore about *real proof* generation, not
about untested cross-lane logic.

### 16. Fraud verdict mapping — `IntmaxRollup.sol:2168-2194`
Checks: `MLE_INVALID = 0`, `VALID = 1`, `UNEVALUABLE = 2`, `STARVED = 3`, `PI_MISMATCH = 4`. `_verifyFraud`
returns false on PI mismatch, reverts on STARVED and on `verdict > VALID`, and only `verdict == 0`
convicts. `_encodedMleVerdict` returns the adapter's byte verbatim, so it relies on the adapter never
returning anything outside 0..4 — which `PinnedMleVerifierV2.fraudVerdictCompact:159-160` guarantees by
mapping `> PI_MISMATCH` to UNEVALUABLE. The adapter is constructor-pinned.
**Dismissed.** An honest valid proof yields VALID (or PI_MISMATCH when the caller supplies a wrong
preimage), never INVALID. The only INVALID sources are an exact four-byte `InvalidMleProof()` from the
strict decoder or the pinned core, both on authenticated bytes.

### 17. Re-check of the fraud-panic hypothesis — `IntmaxRollup.sol:2117-2122`
Deeper than the first pass: `_verifyFraud` precondition 1 requires
`isProofDataAttested(submissionId, _submissions[submissionId].commitment, keccak256(proofBytes), length)`.
`BlobKZGVerifierExt.attestProofData` only stores a digest after `_verifyAndCommit` recomputes the
submission commitment from the reconstructed blob and requires equality (`BlobKZGVerifier.sol:185-198`),
and rejects a conflicting second digest for the same key. `isProofDataAttested` keys on `msg.sender`
(the rollup) plus submission and commitment.
**Dismissed with more confidence.** A fraud caller cannot choose the bytes: they must be the exact bytes
whose blob reconstructs the committed KZG commitment. So a decoder panic is a property of the producer's
own posted proof, and classifying it INVALID is correct rather than attacker-steerable.

### 18. Rollback ordering and the post journal — `IntmaxRollup.sol:2262-2318`, `CloseFundingMaterializer.sol:363-381`
Checks: `_truncateSubmissions` walks submissions newest-id first; `_rollbackBatch` walks each batch's
block range from `endBlockNumber` down to `startBlockNumber`, calling `rollbackPost` per height; the
materializer pops its per-channel stack and requires the top to match, returning early for heights that
were never channel posts. `_rollbackBatch` deliberately does not restore the live pending deposit or
registration accumulators (H-1).
**Dismissed.** Global descending order means each channel's `lastPostedBlock` unwinds exactly. A rollback
can lower `lastPostedBlock`, but it can only remove *unfinalized* posts; a burn is payable only from a
finalized root, so a burn that has been paid can never be rolled back out from under a close. No path
found that lets a pre-burn head close after a paid burn.

### 19. Bond accounting — `:1118-1126`, `:1762-1771`, `:1793-1796`, `:2215-2260`
Checks: `_chargeBond` requires `balance >= baseStake + (posted - released) * postStake` and stores
`posted = postIndex`; `withdrawBond` locks `baseStake + unfinalized * postStake` and cannot withdraw
below it; `_releaseBond` only raises `released`; `_truncateSubmissions` decrements `posted` once per
removed submission and forfeits `postStake` per removed post plus `baseStake` once, each capped at the
remaining balance.
**Dismissed.** Posts of one producer have increasing `postIndex` with increasing submission id, and
truncation walks ids descending, so `posted` only ever decrements in descending order and cannot
underflow or fall below `released`. `_forfeitBond` capping at balance keeps `locked` >= `balance` only
when the bond is genuinely fully locked, and a full truncation drives `unfinalized` to zero.

## Not reviewed
- Real-proof generation for the late lanes: needs 20–40 GB, this machine has 16 GB. Not attempted, so no
  claim is made about whether an honest real proof decodes on chain.
- Circuit/AIR layers and the verifier arithmetic cores (see `mle-whir-verifier.md`).

### 20. Cross-check of the fraud-attestation dismissal (assumption audit)
The dismissal rested on "the attested bytes are pinned to the submission's blob". Verified end to end:
- `IntmaxRollup._submit` builds `sub.commitment` with `kzgVerifier.postCommitment(stateRoot, ethBlock, id)`
  (`:1534`), and `postCommitment` hashes `_postedBlobMetadata()`, which reads the **transaction's**
  `blobhash(0..2)` (`BlobKZGVerifier.sol:77-107`).
- `attestProofData` recomputes the commitment from `_verifyAndCommit`, where the versioned hashes come
  from the **sidecar** KZG commitments (`_versionedHash`), and requires equality with `sub.commitment`
  (`:185-192`).
- Versioned hash = `0x01 ‖ sha256(commitment)[1:]`, so equality forces the attacker's sidecar commitment
  to equal the producer's blob commitment; by KZG binding the reconstructed blob is then the posted blob.
- `getSubmission` returns `SubmissionView(commitment, submitter, finalized, submittedAtBlock, stateRoot)`
  and `attestProofData` decodes `(bytes32, address, bool, uint64, bytes32)` in that same order.
**Dismissal now evidence-backed, not assumed.**

### 21. Burn-vs-close — circuit half now verified
`src/circuits/balance/receive_transfer_circuit.rs:220-224` enforces
`prev_block_r <= new_block_r <= public_state.block_number`, and the in-circuit form at `:473-474`
(`public_state.block_number.enforce_ge(new_block_r)`) does the same. The received transfer's
`tx_block_number` must satisfy `tx_block_number <= new_block_r` (`:253-257`, `:492-494`).
Combined with the L1 side — `_verifyWithdrawalSet` requires `ext_commitment` to be an
`isFinalizedStateRoot` (`IntmaxRollup.sol:1940-1950`) — a burn can only be paid from a balance state whose
public state is a finalized root, so its receive cursor and therefore the sender's send block are at or
below the finalized height.
Contract side (already verified): finalized submissions cannot be truncated (`fraudProof` reverts
`SubmissionBeforeFinalizedBlock`; the truncation loop reverts on `sub.finalized`), and
`requireSignedHeadBacking` demands `processedSendBlockNumber >= lastPostedBlock`.
**Therefore a paid burn implies its send block was finalized before payment, and no later close can settle
a fund vector that still contains it. Double spend via rollback is closed.**
