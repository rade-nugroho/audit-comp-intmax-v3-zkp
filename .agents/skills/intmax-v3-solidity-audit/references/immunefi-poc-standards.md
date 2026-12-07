# Immunefi PoC Guidelines, Competition Scope, Severity & Feasibility Standards

Sources: `immunefi.com/audit-competition/audit-comp-intmax-v3/{information,scope,resources}`,
Zendesk `9946217628561` / `18722863230353` / `16913132495377`, `immunefi.com/rules/`.
Local captures: `/tmp/imm/{information,scope,resources}.txt`.

## 0. Identity check (do not repeat the earlier mistake)

`0x5b981D04C95dDDeFA85B84441769D934cb745876` is the **Immunefi public reward vault** (21,000 USDC),
not the INTMAX rollup. Verified against the Information tab ("Public vault address") and Etherscan token
holdings. No INTMAX contract is deployed there. There is nothing to reverse engineer at that address.

## 1. Competition overview, scope and eligibility

### Metadata and timeline

| Item | Value |
|---|---|
| Pool | USD 21,000 in USDC on Ethereum (primary 14,700 / All Stars 4,200 / podium 2,100) |
| Unlock | Full pool unlocks with ≥ 1 valid bug; otherwise 15 % (USD 3,150) via Insight formula |
| Size | ~27,983 LoC reported on the page; ~29,900 nSLOC by the resources tab (72 + 22 files) |
| KYC | Not required |
| Start | 2026-12-07 **10:00 UTC** |
| End | 2026-12-20 **23:00 UTC** |
| Project resolution | 2026-12-30 |
| Results frozen | 2026-12-31, final dispute deadline 2027-01-04 |
| Published / paid | 2027-01-13 / 2027-01-14 |
| Commits | `8a126b95…` (zkp), `47cd45fd…` (plonky2) |
| Response SLA | 48 h on weekdays |

### Assets in scope

1. **Solidity** — `contracts/src`: `IntmaxRollup`, `ChannelSettlementManager`,
   `ChannelSettlementVerifier`, `CloseFundingMaterializer`, `BlobKZGVerifier`, `SafeERC20`,
   `IPinnedMleVerifierV2`.
2. **Plonky2 circuits** — `src/circuits`: balance, channel, validity, withdraw circuits and their
   witness generators. Excluded test-only code: `channel/e2e_flow.rs`,
   `validity/block_hash_chain/nofn_attack.rs`, `test_utils`, `test_fixture` modules.
3. **Plonky3 AIRs** — `src/regev/transfer_stark.rs`: channel transfers, channel updates, withdrawal
   claims, balance refresh.
4. **On-chain MLE/WHIR verifier** — `mle/contracts/src`: `PinnedMleVerifierV2`, `MleVerifierV2` and
   imports, including `generated/MleWhirV2.sol` and `generated/WhirProfilesV2.sol`.
5. **Supporting code**, only where in-scope code uses it: `src/falcon_sig`, `src/poseidon_sig/list.rs`,
   `src/regev/hash_sig.rs`, `src/constants.rs`, `src/utils`, `src/common`, `src/ethereum_types`; the
   Regev layer (`src/regev/{encrypt,keys,params,mod}.rs`) and `vendor/regev-plonky3-5495eda`; INTMAX's
   own patches in `vendor/p3-fri` and `vendor/p3-merkle-tree`.

### Explicitly out of scope

- Everything in `intmax3-zkp` outside the assets: `node/`, `hosting/`, `api/`, wallet, services and
  binaries; the rest of `src/` (incl. `slot_view.rs`, `l1_raw_transaction.rs`, `blob_sidecar.rs`,
  `live_balance_service.rs`, `wallet_core.rs`, `wasm_wallet.rs`, `src/bin`); `src/deprecated`;
  `src/wrapper_config`; the native Falcon signer in `src/falcon_sig/vendor`; `contracts/script`,
  `contracts/test`, `doc/`.
- Test-only code in `src/circuits` (same four paths as above).
- Code in the supporting modules that no in-scope circuit or `state_update_verifier.rs` uses.
- Upstream Plonky3 code INTMAX did not change; the unused Plonky3 0.4.2 copies in `vendor/plonky3`.
  The Plonky2 Rust fork is out of scope, INTMAX's changes included.
- Contract code no deployed path can reach: retired always-revert entry points
  (`submitSpecialClose`, `submitLateOutgoingDebitCorrection`, `authorizeCloseFunding`,
  `materializeNative`/`materializeERC20`), `LegacyTerminalChildFundingMaterializer`, the local-chain
  5-arg `postBlockAndSubmit`, verifier test helpers.
- Everything in `intmax-plonky2` except the verifier contracts: the Plonky2/Starky/field Rust fork,
  `mle/src` (prover + Rust verifier), legacy contracts (`MleVerifier.sol`, `Plonky2GateEvaluator.sol`,
  `SumcheckVerifier.sol`, `TranscriptLib.sol`, `ConstraintEvaluator.sol`, `EqPolyLib.sol`,
  `GoldilocksField.sol`, `PackedClaimLib.sol`, `generated/MleWhirV1.sol`), tests, gas profiling, Lean,
  papers.
- Attacks on the primitives themselves (Falcon-512, Regev/LWE, Poseidon, Keccak), or needing more work
  than the design points (WHIR ≈101.5 bits, recursion Poseidon ≈95 bits, Regev STARK ≈100 bits).
- All co-signers colluding; a co-signer refusing to sign; producer censorship/delay; Ethereum's KZG
  setup; off-chain services offline; deployments with `--regev-test-proofs` / `diagnostics` or circuits
  built without `authenticated-tail-receive`; deployer/admin registrations the code allows; rebasing
  tokens; the known issues below.
- Default Immunefi exclusions: third-party oracle data, basic economic/governance attacks (e.g. 51 %),
  lack of liquidity, Sybil, centralization risks.

### Severity mapping (no Low)

| Band | Impacts |
|---|---|
| Critical | Protocol insolvency; soundness bug in a ZK circuit / Plonky3 AIR / on-chain MLE/WHIR verifier (a false statement accepted on L1 or by co-signers); direct theft of user funds at rest or in motion (other than unclaimed yield); permanent freezing of funds |
| High | Revealing a holder's encrypted balance, a transfer amount, or a Regev secret key to anyone other than its owner, beyond what close claims disclose by design; temporary freezing ≥ 24 h |
| Medium | Smart contract unable to operate due to lack of token funds; griefing |

Verifier liveness is paid through the **freezing** impacts (permanent → Critical, ≥ 24 h → High), not as
a separate Medium. There is no Low. Insights are accepted under Immunefi's Insight rules.

### Trust assumptions

- **In scope**: a block producer posting an invalid block or proof that the contracts accept; how the
  in-scope code implements, parameterises and constrains the cryptographic primitives; the on-chain
  verifier's own correctness.
- **Privileged roles** are trusted for the actions below. Deployer and block-producer admin are
  timelocks, fixed at deployment. Nothing is pausable or upgradable; the nine on-chain verifiers are
  fixed and have no owner and no state-changing functions.

  | Role | Holder | Powers |
  |---|---|---|
  | Deployer | Timelock | Fixed at deployment, cannot rotate. Registers tokens (append-only), channels, settlement Managers; sets the KZG verifier once; sets the block-producer admin and producers; chooses verifier cores, adapters and configurations. Cannot pause, upgrade, swap verifiers, change stakes or periods, or move escrow. |
  | Block producer admin | Timelock | Adds or revokes block producers; may post blocks. |
  | Block producers | Single key | Allow-listed and bonded; post blocks with proof data in blobs. A proven-invalid post loses the bond (90 % to the reporter, 10 % to the treasury). |
  | Daemon co-signers | Multisig | 2–8 per channel; every co-signer must sign each channel state; they hold the exit kit. |
  | Fraud treasury | Single key | Fixed at deployment; receives 10 % of forfeited bonds; no other powers. |
- **Tokens**: fee-on-transfer and hook-skimming fail closed (deposit and ERC-20 payout revert unless the
  measured delta equals the amount). Rebasing unsupported; the deployer-curated registry is the control.
- **Anyone** may finalize, submit fraud proofs, attest proof data, pay withdrawals, submit or cancel a
  close, and claim. Harm caused by any caller doing these is in scope.

### Intended behaviour (not bugs)

- One co-signer can stall its channel (warn 1 min, halt 5 min, auto-close after 24 h on the last fully
  signed state). All co-signers together can reallocate the channel's funds.
- Producers are allow-listed and may censor or omit; there is no forced inclusion.
- Anyone may remove a block not finalized within 3,600 L1 blocks; removal forfeits nothing and drops
  every later block.
- `finalize` returns `false` instead of reverting on an invalid proof.
- Fraud is proven only on an exact `InvalidMleProof()` verdict. Out-of-gas or unevaluable never convicts.
- No signature waits for Ethereum. A signed payment whose block never reaches L1 cannot settle, be
  received, or be closed on; the close falls back and later payments roll back.
- A pre-burn state cannot close; a burn cannot post after a freeze.
- A channel can close one version older than its latest state when a withholding coordinator spends a
  cancel (bounded misallocation).
- Withdrawals accepted against any finalized root; nullifiers prevent double spend.
- Delegates who joined after Manager deployment cannot request a close, but can claim.
- Close claims reveal recipient, token and amount.
- Deposits from addresses with no slot are credited to the bootstrap delegate slot and refunded by hand.
- Falcon aggregate proof accepts duplicate keys; close and cancel enforce distinct members.
- A rollback does not restore pending deposit and registration chains.
- Channel holds up to 2^20 balance holders. The on-chain verifier sets no delegate ceiling; claim
  circuits bound `member_count + delegate_count ≤ 2^20`.
- A late-deposit refund needs a block posted and finalized after the deposit.
- Each verifier adapter and core is pinned to one chain id and one circuit configuration.

### Publicly disclosed known issues (invalid if re-reported)

| ID | Issue |
|---|---|
| KI-01 | Exit kit anchored inside a validity candidate cannot close; close falls back to the newest backable head and later payments roll back (§2.11) |
| KI-02 | No delegate-count ceiling; one-transaction truncation; late-incoming cursor stall |
| KI-03 | Zero-amount sends consume credit budget (64 force refresh); cell credited past 2^64 undecryptable; duplicate signatures tolerated; `small_block_number + 1` unpinned; `withdraw` takes synthetic recipients |
| KI-04 | `N>2` MMCS schedule binding in the vendored Merkle library (C06 residual); no production instance |
| KI-05 | `aux_data == tx_leaf_hash` not proved in-circuit (F-AUX-1), residual by design |
| KI-06 | `registerChannel` checks no member signature (registration consent) |
| KI-07 | KZG trusted setup is caller-supplied; affects the DA guarantee only (B-6) |
| KI-08 | One operator holds all co-signer keys of a channel as deployed (D-1) |
| KI-09 | Late-incoming adapter checked at deployment only for pin, not configuration digests; frozen-channel sub-blocks are a manual producer stop |
| KI-10 | Documentation drift (gas figures, runbook banner, 128-bit addendum) |
| KI-11 | `fraudVerdictCompact` can consume ~95 % of an honest proof's gas before rejecting |
| KI-12 | No Merkle leaf/node domain separation (leaf length 64 only at `numVariables 4`); Poseidon partial-round constant asymmetry |
| KI-13 | Findings F-1..F-11 in public issue #35 at `3e2d45c`, where still applicable |
| KI-14 | Co-signer payload decoding builds every ciphertext row before checks; ~2 MB body → GB allocation. Fix in open PR #39, not merged |

Also public: anything disclosed in the in-scope repos before the competition, and limitations stated in
code comments at the commits. A report on a root cause already in INTMAX's internal reviews is valid
**only if the fix is incomplete or introduces a new bug**.

**Private** known issues (not publicly disclosed) pay full severity and unlock the pool. A private
issue disclosed during the competition becomes public.

### Limited testing, still in scope (full severity)

- Late-incoming adapter has no cross-lane real-proof tests (§2.8); `claimLateDeposit` untested on chain
  with a real proof (§2.12).
- Release evidence outstanding: independent cryptographic review, public-chain end-to-end payout with
  production key custody, clean-clone rebuild with bytecode match.
- Verifier areas the 18 Sep re-audit did not verify: coset/bit-reversal conventions, WHIR mutation tests
  beyond n=10, `PoseidonGateExt3`, `CosetInterpolationGateExt3`, `circuit_digest` coverage of `luts`.
- Open release gates in `mle/README.md`: Fiat–Shamir/grinding theorem with an oracle budget, parent
  composition with the Poseidon recursion, external crypto review, fixture migration + acceptance matrix.
- The 7 Nov gas rewrite and 26 Nov proof-of-work change postdate every verifier review.

## 2. PoC rules (generic + competition override)

Generic (Zendesk `9946217628561`, `18722863230353`):
- Runnable code, not pseudocode, not a list of steps, not "just the project's contracts".
- Local fork / local chain only. Never mainnet or a public testnet.
- Print each step and the funds at risk. State dependencies, config, env vars, and exact commands.
- No unit-test-only PoC, no partial PoC, no screenshots of code.

Competition override (Scope tab — this wins):
- PoC runs in the **repo's Foundry or Rust suites** at the competition commits, circuits built with
  `authenticated-tail-receive`; in-scope code unmodified.
- **Circuit / Plonky3 AIR soundness PoC MAY change witness generation, trace generation, or prover
  tooling** to build the false proof. Constraint code, AIR code, verifier code and verifier data stay
  unchanged, and the false proof must verify against the circuit as built at the commit. This is the one
  place where "modify the code" is legitimate.
- On-chain verifier PoC = Foundry test where `PinnedMleVerifierV2`, built with a production config from
  `contracts/test/data/*_mle_config.json`, accepts crafted proof bytes. Proof bytes may come from
  modified prover tooling; verifier + config unmodified.
- Circuit PoCs need 20–40 GB RAM. Full circuit suite ~37 GB; run module by module.
- Never test the Sepolia deployment or any public network.

## 3. Feasibility Limitation Standards (payout only, never severity)

- Impact and severity are computed first, separately. Feasibility only changes the amount paid.
- **Chain rollbacks**: not a valid downgrade reason.
- **Pre-impact bug monitoring**: one level only if automated tooling prevents the exploit with 100 %
  objective certainty; if human action is required, both detection and prevention must be 100 % certain.
- **Attack investment amount**: high capital is generally not a downgrade reason; ≥ USD 100 M is
  case-by-case; flashloans valid if liquidity exists at submission (or is expected within 12 months).
- **Financial risk to the attacker**: downgrade only when the risk massively outweighs the reward. Low
  ROI alone is not enough; high risk with high return is not enough either. Judged from an external
  user's view, not from project-only information.
- **Griefing**: USD 1 → ≤ USD 10 damage is griefing; USD 1 → ≥ USD 100 damage is not; between is
  case-by-case. Applies to High/Critical findings where the attacker gains no profit.
- **Privileged addresses**: a vector that *requires* a privileged address is out of scope; merely being
  *affected* is not. A bug that grants new privilege may be downgraded one level.
- **Undeployed GitHub code**: valid only if the project states it ships unchanged and the asset is in
  scope; scaling factors go to the minimum.

INTMAX-specific: impact is assessed on the code at the commits under the most impactful conditions the
design plausibly allows. A concrete verifier/circuit/STARK bug that accepts a false proof with *less*
work than the stated design points is in scope.

## 4. `forge-poc-templates` workflow

```bash
forge init --template immunefi-team/forge-poc-templates --branch <default|reentrancy|flash_loan|price_manipulation|sandwich>
cast interface <addr> -o src/external/interfaces/IExample.sol -n IExample
cast etherscan-source <addr> -d src/external
```

- Extend `PoC` (`src/PoC.sol`), apply `modifier snapshot(address _user, IERC20[] memory _tokens)`.
  `address(0)` in the token array means native ETH.
- The modifier prints pre-balance, post-balance, and profit. `setLogLevel(0|1)` switches compact/table
  output; `setAlias(addr, "name")` labels accounts.
- Run `forge test -vv --match-path test/<PoCTest>.t.sol`.
- For INTMAX, prefer the repo's own `CloseE2EBase` / `CloseSettlementBase` fixtures over a fresh
  template: they already derive the cohort addresses.

## 5. `Web3-Security-Library` checklist

Repo: `immunefi-team/Web3-Security-Library`. Sections: Blockchain Concepts, BugFixReviews, HackAnalyses,
Smart Contracts, Tools, Vulnerabilities, Check This Out.

`Vulnerabilities/README.md` classes to cross-check on the Solidity layer: bad arithmetic (decimal
assumptions, external-function assumptions), underflow/overflow, reentrancy, uninitialized
contract/proxy, `delegatecall` injection, weak access control (unprotected functions, signature
verification, `tx.origin`, `msg.value` reuse), wrong standard implementation, flashloans, oracle
manipulation, unchecked call return, MEV/reorg, bad randomness, known-vulnerable components, bridges.

The library is generic EVM material. It does not cover validity proofs, statement binding, or ZK
soundness. Use it as a second pass on `contracts/src`, not as the main method.

## 6. Where the real work is

For INTMAX the highest-value classes are not in that checklist. They are: statement/limb binding,
transcript commit-before-challenge order, escrow-vs-close ordering, nullifier and cap accounting, and
cross-contract state-machine interleavings. See `../../../notes/DEEPLEARN.md` §7.
