---
name: intmax-v3-solidity-audit
description: >-
  Architectural map, cross-contract security invariants, public-input layouts,
  full INTMAX v3 design spec, plonky2_mle wire-v3 PCS architecture, official
  Immunefi competition scope and severity mapping (Critical/High/Medium, no
  Low), trust assumptions, KI-01..KI-14 known issues, PoC rules and feasibility
  standards for the INTMAX v3 audit competition (IntmaxRollup,
  ChannelSettlementManager, ChannelSettlementVerifier, CloseFundingMaterializer,
  BlobKZGVerifier, SafeERC20, IPinnedMleVerifierV2, and polygon-plonky2
  MLE/WHIR verifier). Use when auditing, analyzing, writing PoCs for, or
  modifying contracts/circuits in this repository.
---

# INTMAX v3 Solidity Contracts Reference & Audit Guide

Scope: `contracts/src/` at commit `8a126b9584c7ec010b18515eb5615dba8fa643f4`.

## Contract Architecture & Trust Boundaries

1. **`IntmaxRollup`** (`contracts/src/IntmaxRollup.sol`) — Core validity-proof rollup, posting rounds, multi-token escrow (ETH `tokenIndex == 0` + set-once ERC-20 registry), channel registration (single source of truth for member sets & BP identity), fraud proofs / timeout truncation, and pull-payment withdrawals.
2. **`BlobKZGVerifierExt`** (`contracts/src/BlobKZGVerifier.sol`) — EIP-4844 `SimpleCoder` 1–2 blob reconstruction, barycentric evaluation over 4096 bit-reversal-ordered BLS12-381 roots of unity, EIP-4844 point-evaluation precompile (`0x0a`, fixed 50,000 gas), and permissionless KZG attestation journal consumed by `IntmaxRollup.finalize`/`fraudProof`.
3. **`ChannelSettlementManager`** (`contracts/src/ChannelSettlementManager.sol`) — Per-channel close lifecycle (`Active` -> `ClosePending` -> `Closed`), two-step close (`requestClose` / `requestCloseAsParticipant` -> `submitCloseIntent` -> `finalizeCloseGuarded`), challenge-window horizon clamp (`H-3` / `R3-2` / `R3-4`), `cancelClose`, withdrawal/post-close/late-incoming claims, and pull-payment payouts.
4. **`ChannelSettlementVerifier`** (`contracts/src/ChannelSettlementVerifier.sol`) — Four constructor-pinned, mutually distinct `IPinnedMleVerifierV2` adapters + strict limb canonicality (`< 2**32`) and equality binding for close (103 limbs), withdrawal claim (50 limbs), post-close claim (58 limbs), and cancel close (29 limbs). Recomputes `closeIntentDigest` (`IMCS`) and `tokenFundsDigest` (`IMTF`).
5. **`CloseFundingMaterializer`** (`contracts/src/CloseFundingMaterializer.sol`) — Signer-independent whole-state close materializer and channel-scoped posting/freeze journal (`bindManager`, `freezeFromManager`, `unfreezeFromManager`, `recordPost`, `rollbackPost`, `attestSignedHeadBacking`, `requireSignedHeadBacking`, `materializeSignedHead`, `claimLateIncoming`, `claimLateDeposit`).
6. **`SafeERC20Lib` / `IERC20`** (`contracts/src/SafeERC20.sol`) — Minimal OZ-compatible safe-transfer helper (accepts empty return data or decodable `true`; rejects 1–31 byte malformed returns and `false`). Callers must enforce reentrancy guards, `code.length != 0` at registration, and `balanceOf`-delta checks.
7. **`IPinnedMleVerifierV2`** (`contracts/src/IPinnedMleVerifierV2.sol`) — Minimal compact-proof verifier ABI (`allowedChainId`, `core`, `verifyCompactPublicInputs`, `fraudVerdictCompact`).

## Detailed References

- [contracts-reference.md](./references/contracts-reference.md) — Per-contract state, PI limb tables, domain tags, and lifecycle rules for all 7 Solidity contracts.
- [design-spec-and-plonky2.md](./references/design-spec-and-plonky2.md) — `doc/design_spec.md` system model, §2.7 invariants, §2.8 known/accepted design items, and `plonky2_mle` wire-v3 PCS architecture & limits (`audit-comp-intmax-v3-plonky2` @ `47cd45fd`).
- [immunefi-poc-standards.md](./references/immunefi-poc-standards.md) — Official competition scope (in/out), severity mapping (Critical/High/Medium, no Low), trust assumptions, privileged roles, intended behaviour, KI-01..KI-14 known issues, PoC rules and overrides, Feasibility Limitation Standards, `forge-poc-templates`, `Web3-Security-Library`.
- `../../notes/DEEPLEARN.md` — Study index: resource map, verified invariants with `file:line`, ranked hunt list, harness plan.

## Critical Cross-Contract Invariants to Verify During Audits

- **Chain-ID & Pinned-Verifier Isolation**: Every value-bearing contract checks `block.chainid == deploymentChainId` (`releaseRuntime`) and constructor-pins `IPinnedMleVerifierV2` adapters + their `core()` to `block.chainid`, rejecting duplicate adapter/core addresses across statement domains.
- **Close-vs-Burn Ordering**: `CloseFundingMaterializer` blocks `recordPost` once a channel is frozen or exited, and `requireSignedHeadBacking` / `_materialize` require `processedSendBlockNumber >= lastPostedBlock[channelId]` (NOT `anchorBlockNumber`) so no close can settle funds already burned in a posted send.
- **Set-Once Escrow Materializer & TFD Re-Hash**: `IntmaxRollup._channelExitMaterializer` can only be set when `totalEscrowed == 0 && registeredTokenCount == 0`. `CloseFundingMaterializer._materialize` recomputes `tokenFundsDigest` (`IMTF`) locally from the Manager's reported `(registry, tokenCount, amounts)` and checks it against the verified `CloseAssetBacking` proof.
- **Finalize Binding & Non-Reverting Rejection**: `IntmaxRollup.finalize` binds `submissionId` to both `sub.stateRoot` and `_batchMetadata[submissionId].endBlockNumber`, requires a KZG attestation in `BlobKZGVerifierExt`, and reports `fullVerify` failures via `FinalizeRejected(id, selector)` while returning `false`.
- **Fraud Proof Soundness**: `fraudProof` only forfeits bonds on a proof-dependent INVALID verdict; unevaluable proofs, gas starvation, and timeout removals (`> 3600` Eth blocks) never convict.
- **Multi-Token Escrow Soundness**: `tokenIndex == 0` is permanently ETH; nonzero indices are set-once contracts (`code.length != 0`); `deposit` enforces exact `balanceOf` delta (fee-on-transfer/rebasing tokens fail closed); all payouts are pull-payment.
- **Challenge-Window Horizon & Response Tail**: `closeChallengeHorizon = firstIntentTimestamp + 2 * challengePeriod`; replacements before the horizon floor the deadline at `now + minResponse`, and replacements in the `[horizon, horizon + minResponse]` tail clamp to `horizon + minResponse`.
- **Disabled / Retired Paths (Fail-Closed)**:
  - `ChannelSettlementManager.submitSpecialClose` -> `SpecialCloseDisabled()`
  - `ChannelSettlementManager.submitLateOutgoingDebitCorrection` -> `LateOutgoingDebitDisabled()`
  - `ChannelSettlementManager.authorizeCloseFunding` & `CloseFundingMaterializer.materializeNative` / `materializeERC20` -> `CooperativeCloseFundingDeprecated()`

## Setup, Rust & Foundry Verification Workflow

1. Ensure the pinned `contracts/lib/polygon-plonky2` submodule (`47cd45fddb4e9d25989b28e4241029f4f9d22f32`) is initialized before running `cargo` or `forge`:

```bash
git submodule update --init --recursive
```

2. Run Foundry tests from `contracts/` (`solc 0.8.29`, `via_ir = true`, `evm_version = "prague"`):

```bash
cd contracts
forge test
forge test --match-contract <TestContract> -vvv
```

3. Run Rust circuit tests in `--release` mode (debug builds ignore tests via `cfg_attr`):

```bash
cargo test --release
```

Note: `IntmaxRollup` and `ChannelSettlementManager` sit close to the EIP-170 24,576-byte runtime limit; check `forge build --sizes` when modifying Solidity code. For Immunefi PoC submission rules and feasibility standards, consult [immunefi-poc-standards.md](./references/immunefi-poc-standards.md).
