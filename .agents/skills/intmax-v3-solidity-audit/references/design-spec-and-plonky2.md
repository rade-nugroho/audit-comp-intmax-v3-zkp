# INTMAX v3 Design Spec & `plonky2_mle` Wire v3 Reference

Sources:
- `doc/design_spec.md` (`8a126b9584c7ec010b18515eb5615dba8fa643f4`)
- `immunefi-team/audit-comp-intmax-v3-plonky2` `mle/README.md` (`47cd45fddb4e9d25989b28e4241029f4f9d22f32`)

## 1. INTMAX v3 System Overview (`doc/design_spec.md`)

- **Accounts = Channels**: Every rollup account is a 32-bit channel id with 2–8 cosigners (*sig-cluster*, post-quantum Falcon-512 N-of-N over Poseidon hash of `hash(H1, H2)`) and up to `2^20` total balance holders (*delegates* do not sign; delegates can join via cosigner-signed state and are never removed).
- **Encrypted Balances**: Per-member balances are Regev/LWE ciphertexts (fixed params: dimension `2048`, `eta = 2`, 256 plaintext digits; up to 10 tokens per channel). Homomorphic credits consume a 64-credit noise budget per cell before refresh is required.
- **Two Transfer Types (MECE)**:
  - **Intra-channel (`H2 = 0`)**: off-chain co-sign with small Regev STARK (`channelTxZKP`, decrypted form only; legacy witnessed form refused).
  - **Inter-channel (`H2 = tx_tree_root`)**: atomic signature = debit + authorization (`channelUpdateZKP` with minus/plus delta ciphertexts). Destination imports via *fund import* (IMUI unapplied leaf) + *bundle apply*.
- **Partial Withdrawal (Burn)**: Inter-channel send to the reserved burn channel; paid on L1 via ordinary withdrawal proof (`withdrawNative` / `withdrawERC20`).
- **Channel Exit & Close Game**:
  - Deposit import is a single signed head (`L1DepositImport`, no intermediate head).
  - Freeze (`requestClose` / `requestCloseAsParticipant`) -> 10-min grace -> `submitCloseIntent` (requires attested 35-limb `CloseAssetBacking` proof with `processedSendBlockNumber >= lastPostedBlock`) -> challenge window -> `finalizeCloseGuarded` -> `materializeSignedHead` -> withdrawal / post-close / late-incoming / late-deposit claims.
  - Every sig-cluster must include at least one native *daemon signer* (`require_daemon_signer`); browser sessions are delegates only.
  - Whole sig-cluster replicates private Balance state for failover and burn/late-deposit liveness.

## 2. Core System Invariants (`doc/design_spec.md` §2.7)

| Invariant | Enforcement Point |
|---|---|
| One successor per predecessor per signer key | Native durable ledger + browser IndexedDB fence |
| No in-channel signature on kit-pending head | `require_prepared_exit_kit` |
| Head closes only with exact fund vector | `IMTF` in `IMCH` + 35-limb backing + `_materialize` local recompute |
| Pre-burn head cannot close after burn posts | `processedSendBlockNumber >= lastPostedBlock[channelId]` |
| Burn cannot post after freeze | `CloseFundingMaterializer.recordPost` reverts whole batch |
| Each nullifier pays once | Rollup `_consumeWithdrawalGuard`, Manager `_accrueWithdrawal` |
| Incoming delta claimable only by addressed slot | Receiver key digest in tx-leaf wing, rebuilt from opened slot leaf |
| Per-token caps | `finalizedChannelFundAmount[t] + lateIncomingFundAmount[t]` |
| Materializer fixed before any escrow exists | `registerSettlementManager` requires `totalEscrowed == 0 && registeredTokenCount == 0` |
| Canonical decoding everywhere | Out-of-field words error (never silently reduced); no panics on peer input |

## 3. Known Open / Accepted Design Items (`doc/design_spec.md` §2.8 — Avoid Duplicate/Out-of-Scope Reports)

- **EIP-7825 / Fusaka 2^24 gas cap**: `submitCloseIntent` (~19.07M gas), `withdrawNative`, and multi-block `finalize` exceed `16,777,216` gas (under 20M envelope); fraud proofs are under the cap.
- **Verifier missing delegate-count upper bound**: intentional owner decision (claim circuits enforce `member_count + delegate_count <= 1024`).
- **Zero-amount send**: valid transition consuming 1 unit of recipient's 64-credit budget; cell credited past `2^64` becomes undecryptable (known design item).
- **Sub-block with all-zero `keyIds`**: intentionally not treated as a channel post (cannot be refused by frozen channel and does not move `lastPostedBlock`).
- **Lean / paper drift**: `doc/audit/lean-current-source-manifest.json` and `paper/mle_whir_v1_security.md` are known to lag code.
- **Unreachable MMCS `N > 2` schedule binding**: all production MMCS instances are binary.

## 4. `plonky2_mle` Wire v3 PCS (`audit-comp-intmax-v3-plonky2` @ `47cd45fd`)

- **Protocol**: Replaces Plonky2 univariate FRI with dense multilinear extensions, two `Fp3` (`Fp[theta]/(theta^3 - 2)`, Goldilocks `p = 0xffffffff00000001`, inner ext2 non-residue `7`) sumchecks, norm/logUp permutation argument, and grouped WHIR PCS.
- **Canonical Identifiers**:
  - Compact magic: `MLEWHIR3`
  - Outer transcript: `plonky2-mle-outer-v3`, packed schema: `mle-whir-packed-schema-v3`, WHIR session: `plonky2-mle-whir-split-v3`
  - PI domains: `public-input-aggregation-challenge-v3` (`eta`), `public-input-mix-challenge-v3` (`xi`)
- **Three Ordered Packed Commitment Groups**:
  1. `preprocessed = constants || sigmas`
  2. `witness = wires`
  3. `norm_inverse = norm(A_0)^-1 || ... || norm(B_{R-1})^-1`
  - Two terminal row points (`log`, `gate`) -> 6 claim cells (bound-cell mask `0x1f`; `gate/norm_inverse` is WHIR-authenticated but not terminal-used).
  - Direct PI binding in joint degree-5 sumcheck: `D_PI(x) = sum_i eta^i * eq(row_i, x) * (W_{c_i}(x) - PI_i)`, `joint(x) = norm/logUp(x) + xi * D_PI(x)`.
- **Commit-Before-Challenge Order**:
  1. Absorb statement, config digest, WHIR IDs, `preprocessed` & `witness` roots -> sample `eta`, `beta`, `gamma`.
  2. Commit `norm_inverse` root -> sample `xi`, `lambda`, `rho`, `kappa`, `tau_log`, `gate_alpha`, `gate_tau`.
  3. Row rounds: absorb 5 non-constant log coeffs + gate coeffs -> sample independent `Fp3` log & gate challenges.
  4. Absorb all 6 ordered constituent-claim slots -> sample 2 independent `Fp3` index points -> WHIR verification.
- **Decoder & Resource Caps (Fail-Closed)**:
  - Max row vars: `13`, routed wires: `80`, constituent width: `160`, index bits: `8`, gate constraints: `123`, gate round degree: `10`, gate rows: `255`, public inputs: `256`, circuit-digest limbs: `4`. Lookup tables unsupported (fail closed).
  - Compact caps: WHIR NARG `1,904 B`, WHIR hints `104,888 B`, compact proof `253,921 B` (fits 2 SimpleCoder blobs).
  - Canonicality: every base/Ext3 limb `< p`, exact lengths, exact EOF, no zero WHIR final-fold divisors.
  - V1 / wire-v2 isolation: accepting any V1 or wire-v2 proof in V2/wire-v3 entry points is a security failure.
- **Known Security Profile / Release Gates**:
  - Target 105 at inverse rate `2^-6` (~101.535 bits aggregate generic work; conservative raw-oracle bound ~69.535 bits at `H = 2^32`); parent Goldilocks Poseidon recursion ~95 bits. Not a 128-bit system.
- **Key Contracts in Submodule (`mle/contracts/src/`)**:
  - `MleVerifierV2.sol`, `PinnedMleVerifierV2.sol` (stores 5,664-byte config in `STOP`-prefixed data contract read via `EXTCODECOPY`), `CompactMleProofV2.sol`, `OuterLogupExt3Verifier.sol`, `Plonky2GateEvaluatorExt3.sol`, `PackedClaimExt3.sol`, `TranscriptV2.sol`, `spongefish/SpongefishWhirVerify.sol`.
