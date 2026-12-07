# INTMAX v3 — deep-learn index

Study base for the Immunefi **Audit Comp | Intmax V3** (7–20 Dec 2026, pool USD 21,000, no KYC).
Every fact below was read from the sources named in each row. Line numbers are at the pinned commits:

- `intmax3-zkp` @ `8a126b9584c7ec010b18515eb5615dba8fa643f4` (this repo)
- `intmax-plonky2` @ `47cd45fddb4e9d25989b28e4241029f4f9d22f32` (`contracts/lib/polygon-plonky2`)

> Corrections to earlier notes:
> `0x5b981D04C95dDDeFA85B84441769D934cb745876` is **not** the rollup. It is the **Immunefi public
> reward vault** (21,000 USDC, matches the competition page and Etherscan token holdings). There is no
> deployed INTMAX contract to read on Etherscan; the target is a Sepolia build from the commit, and
> testing against it is forbidden.

---

## 1. Resource map — what each link teaches

| # | Resource | Use in this audit |
|---|---|---|
| 1 | Immunefi *PoC Guidelines and Rules* (`9946217628561`) | Defines what counts as a PoC: runnable, forked/local, print statements, no unit-test-only PoC, no partial PoC, funds-at-risk estimate. |
| 2 | Immunefi *Web3 PoC guidelines* (`18722863230353`) | Web3 detail: mainnet fork (Hardhat/Foundry), no screenshots of code, dependency list, clear per-step output, never touch public testnet/mainnet. |
| 3 | Immunefi *Feasibility Limitation Standards* (`16913132495377`) | Payout-only rules: chain rollbacks, pre-impact monitoring, attack investment amount, financial risk to attacker, griefing ratio, privileged-address and undeployed-code rules. Impact/severity are decided first, separately. |
| 4 | `immunefi-team/Web3-Security-Library` | Generic EVM checklist (bad arithmetic, reentrancy, uninitialized proxy, delegatecall, access control, tx.origin, `msg.value` reuse, standard misuse, flashloan, oracle, unchecked call, MEV, randomness, known-vuln deps). Use as a cross-check on the Solidity layer only. |
| 5 | `immunefi-team/forge-poc-templates` | PoC harness: `PoC` base contract, `snapshot(address, IERC20[])` modifier (address(0) = native), pre/post/profit printing, `cast interface` / `cast etherscan-source` helpers, template branches (`default`, `reentrancy`, `flash_loan`, `price_manipulation`, `sandwich`). |
| 6 | Etherscan `0x5b98…5876` | Immunefi reward vault. Context only. **No protocol code here.** |
| 7 | `audit-comp-intmax-v3-zkp` (this repo) | Contracts + Plonky2 circuits + Plonky3 transfer AIRs. |
| 8 | `doc/design_spec.md` | Official protocol spec, N/C/G line ids. §2.7 invariants, §2.8 owner decisions, §2.9–2.12 change log. |
| 9 | `audit-comp-intmax-v3-plonky2` | On-chain MLE/WHIR verifier (`mle/contracts/src`) that wraps Plonky2 validity proofs. |
| 10 | `mle/README.md` | Wire-v3 protocol, transcript order, caps, gas/size budgets, security accounting, **remaining release gates**. |

Local reference copies: `/tmp/immrefs/Web3-Security-Library`, `/tmp/immrefs/forge-poc-templates`.
Full competition text saved at `/tmp/imm/{scope,resources,information}.txt`.

---

## 2. Competition facts (from `scope` / `resources` / `information`)

| Item | Value |
|---|---|
| Window | Start 2026-12-07 10:00 UTC, end 2026-12-20 23:00 UTC |
| Pool | USD 21,000 (primary 14,700 / All Stars 4,200 / podium 2,100), paid in USDC |
| Scope size | ~27,983–29,900 nSLOC: 72 files in `intmax3-zkp`, 22 in the verifier |
| Severity bands | Critical / High / Medium. **No Low.** |
| PoC | Required for every report. Circuits need 20–40 GB RAM; full circuit suite ~37 GB. |
| Build | `cargo build --release --features authenticated-tail-receive`, `forge test` with Foundry **1.5.1** |
| Known issues | Public KIs are unpaid; **private** known issues pay full severity and unlock the pool |

In scope (exact):
- `contracts/src`: `IntmaxRollup`, `ChannelSettlementManager`, `ChannelSettlementVerifier`,
  `CloseFundingMaterializer`, `BlobKZGVerifier`, `SafeERC20`, `IPinnedMleVerifierV2`.
- `src/circuits`: Plonky2 circuits + witness generators, minus `channel/e2e_flow.rs`,
  `validity/block_hash_chain/nofn_attack.rs`, `test_utils`, `test_fixture`.
- `src/regev/transfer_stark.rs`: Plonky3 AIRs.
- `mle/contracts/src`: `PinnedMleVerifierV2`, `MleVerifierV2` + imports, incl. generated
  `MleWhirV2.sol`, `WhirProfilesV2.sol`.

Out of scope (highlights): `node/`, `hosting/`, `api/`, wallet, most of `src/`, `src/deprecated`,
`contracts/script`, `contracts/test`, `doc/`, retired always-revert entry points, legacy V1 verifier
contracts, `mle/src` prover/Rust verifier, Lean models, and attacks on the primitives themselves
(Falcon-512, Regev/LWE, Poseidon, Keccak) or beyond the stated design points (WHIR ≈101.5 bits,
recursion Poseidon ≈95 bits, Regev STARK ≈100 bits).

Severity mapping (the whole table):
- **Critical**: protocol insolvency; soundness bug in circuit / Plonky3 AIR / on-chain verifier
  (a false statement accepted on L1 or by co-signers); direct theft of user funds; permanent freezing.
- **High**: revealing a holder's encrypted balance, a transfer amount, or a Regev secret key to anyone
  other than its owner (beyond what close claims disclose by design); temporary freezing ≥ 24 h.
- **Medium**: contract cannot operate for lack of token funds; griefing.

---

## 3. PoC rules that decide payout

Competition-specific, overrides the generic Zendesk text:

1. PoC runs in the **repo's own Foundry or Rust suites** at the competition commits, circuits built with
   `authenticated-tail-receive`. In-scope code unmodified.
2. **Circuit/AIR soundness PoC may change witness generation, trace generation, or prover tooling.**
   Constraint code, AIR code, verifier code and verifier data must stay unchanged, and the false proof
   must verify against the circuit as built.
3. **On-chain verifier PoC** is a Foundry test that makes `PinnedMleVerifierV2` (built with one of
   `contracts/test/data/*_mle_config.json`) accept crafted proof bytes. Proof bytes may come from
   modified prover tooling; verifier + config unmodified.
4. Never test the Sepolia deployment, any public testnet, or mainnet.

Generic rules still apply: no unit-test-only PoC, no pseudocode, no partial PoC, print each step and the
funds at risk, state exact commands and dependencies.

Feasibility (payout only, never severity):
- Chain rollback is **not** a valid downgrade reason.
- High capital is generally not a downgrade reason; ≥ USD 100 M is case-by-case; flashloans valid if
  liquidity exists.
- Financial risk to attacker downgrades only when risk massively outweighs reward.
- Griefing ratio: USD 1 → ≤ USD 10 damage = griefing; USD 1 → ≥ USD 100 damage = not griefing; between
  is case-by-case.
- Pre-impact monitoring downgrades one level only with 100 % objective certainty of detection *and*
  prevention.
- Privileged-address attack vectors are out of scope (unless a bug grants the privilege).
- Undeployed GitHub code: impact treated as real only if the project states it ships unchanged; scaling
  factors go to minimum.

---

## 4. What the system is (simple description)

INTMAX3 is a payment rollup on Ethereum. Ethereum holds all money. The rollup only records who is owed
what.

- An account is a **channel**: a 32-bit id. A channel has 2–8 **co-signers** and up to 2^20 **balance
  holders** (delegates do not sign).
- Balances are **Regev (LWE) ciphertexts**. Only the holder can decrypt their own row.
- Inside a channel, a transfer is proved with a **Plonky3 STARK** and becomes final when every
  co-signer signs the new state with **Falcon-512**.
- Between channels, a bonded, allow-listed **block producer** posts blocks with proof data in EIP-4844
  blobs. Anyone can **finalize** with a Plonky2 validity proof, wrapped as an **MLE/WHIR** proof and
  checked on chain.
- To exit, a holder closes the channel on L1 through a challenge game. Funds move from the rollup to a
  per-channel **settlement Manager**. Holders claim with ZK proofs. A partial withdrawal is a burn paid
  by the ordinary withdrawal proof.

### System diagram

```mermaid
flowchart TB
    subgraph L1["Ethereum L1 (holds all funds)"]
        R["IntmaxRollup<br/>escrow + bond + nullifiers"]
        K["BlobKZGVerifierExt<br/>EIP-4844 point-eval + attestation"]
        V["PinnedMleVerifierV2<br/>(per statement domain)"]
        M["ChannelSettlementManager<br/>(one per channel)"]
        F["CloseFundingMaterializer<br/>post/freeze journal"]
    end

    subgraph OFF["Off-chain"]
        BP["Block producer<br/>allow-listed + bonded"]
        CS["Co-signers 2..8<br/>Falcon-512 N-of-N"]
        DL["Delegates up to 2^20<br/>Regev balances"]
    end

    BP -- "postBlock (blob proof data)" --> R
    CS -- "sign each channel state" --> BP
    DL --> CS
    R -- "attestProofData" --> K
    R -- "finalize / fraudProof" --> V
    R -- "creditChannelExit (materializer only)" --> M
    M -- "freeze / requireSignedHeadBacking" --> F
    M -- "pullChannelFunds" --> R

    classDef hot fill:#7f1d1d,stroke:#fca5a5,color:#fff
    class R,M,F hot
```

Red boxes = contracts that hold funds. `IntmaxRollup` holds every channel's deposits, producer bonds,
and credited payouts. `ChannelSettlementManager` holds one closed channel's funds until claims.

---

## 5. Close lifecycle (the densest attack surface)

```mermaid
sequenceDiagram
    participant U as Anyone (cosigner or participant)
    participant M as SettlementManager
    participant F as Materializer
    participant R as Rollup

    U->>M: requestClose / requestCloseAsParticipant
    Note over M: Active -> ClosePending<br/>freezeFromManager, nonce++, generation++
    Note over M: wait GRACE_BEFORE_PROCESS_SECS (600s)
    U->>M: submitCloseIntent(103-limb proof)
    M->>F: requireSignedHeadBacking
    F-->>M: processedSendBlockNumber >= lastPostedBlock
    Note over M: challenge window, horizon = now + 2*period
    alt cancel
        U->>M: cancelClose(29-limb proof)
        Note over M: ClosePending -> Active, unfreeze
    else finalize
        U->>M: finalizeCloseGuarded
        Note over M: Closed, per-token caps snapshot
        U->>M: submitWithdrawalClaim (50) / submitPostCloseClaim (58)
        U->>M: claimWithdrawalCredit(nullifier)
        M->>R: pullChannelFunds
    end
```

Verified constants and ordering:
- `GRACE_BEFORE_PROCESS_SECS = 600`, `CHALLENGE_PERIOD_SECS_FLOOR = 86_400`
  (`contracts/src/ChannelSettlementManager.sol:566,197,581`).
- `closeChallengeHorizon = block.timestamp + 2 * challengePeriod` on the first intent
  (`ChannelSettlementManager.sol:1189`).
- Replacement deadline is clamped to `closeChallengeHorizon + minResponse`
  (`ChannelSettlementManager.sol:1161,1245`).
- `cancelClose` zeroes the horizon and restores `Active` (`ChannelSettlementManager.sol:1394`).
- `finalizeCloseGuarded` requires `block.timestamp > challengeDeadline`
  (`ChannelSettlementManager.sol:1480`).

---

## 6. Verified invariants (file:line)

| Invariant | Where | Verified line |
|---|---|---|
| `finalize` binds submission to its own root | `IntmaxRollup.sol` | `1576` |
| `finalize` also binds the batch end height | `IntmaxRollup.sol` | `1600` |
| `finalize` needs a KZG attestation of the exact compact bytes | `IntmaxRollup.sol` | `1607` |
| `finalize` never reverts on bad proof; emits `FinalizeRejected(id, reason)` | `IntmaxRollup.sol` | `1620-1648` |
| Timeout removal is proof-free and forfeits nothing | `IntmaxRollup.sol` | `1696-1704` |
| Reporter gets 90 %, treasury 10 % of the offender's bond | `IntmaxRollup.sol` | `673`, `2202-2207` |
| ETH deposit must equal `msg.value`; ERC-20 deposit must equal exact `balanceOf` delta | `IntmaxRollup.sol` | `1278-1302` |
| Withdrawal nullifier is consumed once | `IntmaxRollup.sol` | `1914-1917` |
| Withdrawal PI length is 17 and anchored to a finalized root | `IntmaxRollup.sol` | `1940-1950` |
| Materializer installs only while escrow and registry are empty | `IntmaxRollup.sol` | `825` |
| Only the materializer may move escrow to a Manager | `IntmaxRollup.sol` | `862` |
| Close cannot settle a head that a posted burn already passed | `CloseFundingMaterializer.sol` | `430-453` |
| `recordPost`/`rollbackPost` keep a per-channel post stack | `CloseFundingMaterializer.sol` | `363-378` |
| Close PI = 103, withdrawal claim = 50, post-close = 58, cancel = 29 | `ChannelSettlementVerifier.sol` | `40,57,58,65` |
| Domains: `IMCS` (close state id), `IMTF` (token funds digest) | `ChannelSettlementVerifier.sol` | `18,44` |
| Members 2–8, participants 2^20, tokens 10 | `ChannelSettlementManager.sol` | `214-228` |
| `FINALIZE_DEADLINE_BLOCKS = 3600` (~12 h) | `IntmaxRollup.sol` | `705` |

---

## 7. Where to hunt (in-scope only)

Ranked by expected value. Each item is a hypothesis, not a finding.

**A. Cross-contract state machine (Solidity, cheapest PoC).**
1. `cancelClose` vs `finalizeCloseGuarded` interleavings: can a cancel land after the deadline snapshot
   and revive a closed channel, or double-count `highestCancelledRevivedStateVersion`?
2. `requestCloseAsParticipant` Merkle proof: participant root immutability, proof-length edge cases,
   delegate that joined after Manager deployment (KI says it cannot request, but *can* claim — check the
   claim path).
3. Late lanes: `claimLateIncoming` / `claimLateDeposit` share one cursor
   (`lateBalanceStateCommitment`, `lateReceiveNullifierUsed`). Can two lanes starve each other, or can a
   late claim exceed the per-token cap `finalizedChannelFundAmount + lateIncomingFundAmount`?
4. `pullChannelFunds` exact-amount semantics vs Manager balance already holding late credits.
5. Multi-token: token index reuse, registry append-only across Manager lifetime, `IMTF` recompute
   mismatch between Manager report and proof.

**B. Statement binding (Solidity + circuits).**
6. Every limb canonicality check (`< 2^32`) and every equality binding: look for a limb that is decoded
   but not compared.
7. `closeIntentDigest` (`IMCS`) and `tokenFundsDigest` (`IMTF`) preimages: any field that the contract
   recomputes differently from the circuit's `src/constants.rs` definition is a Critical candidate.
8. Verifier adapter/core isolation: same core reused across two statement domains, or a chain-id guard
   that a proxy/`staticcall` path skips.

**C. Circuit soundness (Rust, 20–40 GB).**
9. Public-input binding: any PI that is absorbed but not constrained to a witness cell.
10. Inter-channel send: `small_block_number + 1` is not pinned (known, KI-03) — check whether the
    unpinned value can be exploited rather than merely causing a refused head.
11. `aux_data == tx_leaf_hash` is not proved in-circuit (KI-05, residual by design). Confirm no new
    path makes it load-bearing.
12. Plonky3 transfer AIRs (`src/regev/transfer_stark.rs`): degree bounds, boundary constraints, and
    whether the Regev noise budget can be exceeded without failing a constraint.

**D. MLE/WHIR verifier (Solidity, but heavy).**
13. Transcript ordering: any value absorbed after the challenge that binds it.
14. Compact decoder: length prefixes, EOF, zero final-fold divisors, `Fp3` limb canonicality.
15. Resource caps: a proof inside the caps that makes the verifier accept a claim for an uncommitted
    cell (the sixth, `gate/norm_inverse`, is WHIR-authenticated but not terminal-used — check what it
    can influence).
16. `fraudVerdictCompact` gas behaviour (KI-11 says ~95 % of honest gas before rejecting). Find a
    verdict that flips to INVALID under gas pressure.

**E. Privacy (High, not Critical).**
17. Any path that reveals a holder's encrypted balance, a transfer amount, or a Regev secret key beyond
    close claims. Look at error strings, events, `Debug` impls, and revert data that echo ciphertext
    rows or decrypted amounts.

---

## 8. Do not report (public known issues → unpaid)

KI-01 exit kit inside a validity candidate cannot close; KI-02 no delegate ceiling / one-tx truncation /
late cursor stall; KI-03 zero-amount credit burn, 2^64 cell, duplicate signatures, unpinned
`small_block_number + 1`, synthetic `withdraw` recipients; KI-04 `N>2` MMCS binding (not instantiated);
KI-05 `aux_data` not proved; KI-06 `registerChannel` takes no member signature; KI-07 caller-supplied KZG
setup; KI-08 one operator holds all co-signer keys; KI-09 late-incoming adapter pin-only check; KI-10
documentation drift; KI-11 `fraudVerdictCompact` gas; KI-12 no Merkle leaf/node domain separation;
KI-13 findings F-1..F-11 in public issue #35; KI-14 2 MB co-signer payload allocation (fix in PR #39,
not merged).

Also intended, not bugs: a co-signer stalling its own channel; all co-signers colluding; producer
censorship; 3600-block timeout removal; `finalize` returning false; fraud only on an exact
`InvalidMleProof()`; signed-but-unposted payments rolling back; closing one version older after a cancel
spend; withdrawals against any finalized root; delegates joining late cannot request close; close claims
revealing recipient/token/amount; unregistered depositors credited to the bootstrap slot.

---

## 9. Harness plan

```bash
# once
git submodule update --init --recursive        # pins 47cd45fd
cd contracts && forge test                     # Foundry 1.5.1, solc 0.8.29, via_ir, prague

# Rust (release only; debug ignores tests via cfg_attr)
cargo test --release --features authenticated-tail-receive --lib <module>
```

For a contract PoC, copy `forge-poc-templates/src/PoC.sol` (`snapshot(address, IERC20[])`, address(0) =
native) into `contracts/test/` and extend the existing `CloseE2EBase` / `CloseSettlementBase` fixtures.
Do not deploy a new system; reuse the cohort-derived addresses the close tests already compute.

Report skeleton (per Immunefi): impact class → exact commit → setup commands → PoC path → step-by-step
printed output → funds at risk (amount × price at submission) → why feasibility limits do not downgrade
it.

---

## 10. Ruled out this pass (do not redo)

Checked against source and the repo's own tests. These are not findings:

| Hypothesis | Why it is closed |
|---|---|
| `IMTF` preimage differs between Rust and Solidity | Rust builds `[IMTF] ‖ registry[10] ‖ count ‖ amounts[10]` = 92 u32 words (`src/common/channel.rs:582-595`); Solidity packs the same 92 words (`ChannelSettlementVerifier.sol:291-315`); pinned by the shared vector `test_tokenFundsDigest_matchesRustSharedVector` and `token_funds_digest_golden_vector` (`channel.rs:3099`) |
| `IMCS` close-id preimage differs | Both are `[IMCS] ‖ channelId ‖ finalChannelStateDigest ‖ split_u64(freezeNonce)` (`channel.rs:606-620`, Solidity `_closeIntentDigest`) |
| Unbounded cancel → re-close cycle / cancel-proof replay | `CloseLifecycleRedTeam.t.sol:101,173` |
| Zero-length last ladder rung / zero horizon | `CloseLifecycleRedTeam.t.sol:221,436`; fixed by R3-2 / R3-4 (`ChannelSettlementManager.sol:1141-1164`) |
| Accrual cap boundary, underfunded pull, shared withdrawal+post-close budget | `ChannelSettlementAdversarial.t.sol:101,126,143,215` |
| Blob attestation for a different commitment, or conflicting bytes for one key | `BlobKZGVerifier.sol:192` (commitment recomputed and compared), `:197` (`ConflictingAttestation`) |
| One-blob / two-blob SimpleCoder boundary off-by-one | `_fillSimpleCoderBlob` starts blob 1 at `(4096-1)*31 = ONE_BLOB_CAPACITY` (`BlobKZGVerifier.sol:295-320`) |
| Point-evaluation gas griefing | Precompile called with a fixed 50,000 gas, never `gas()` (`BlobKZGVerifier.sol:397-400`) |

## 11. Next steps

1. Read `ChannelSettlementManager.sol:1040-1560` line by line against §2.6 of the spec.
2. Trace `IMCS`/`IMTF` preimages from `src/constants.rs` to both the circuit and the Solidity recompute;
   any byte difference is a Critical.
3. Build the `cancelClose` × `finalizeCloseGuarded` interleaving test first — cheapest, no proof needed.
4. Only then open the circuit and verifier surfaces.
