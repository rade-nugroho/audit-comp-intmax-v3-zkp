# CANDIDATE (unconfirmed) — double payment of one unapplied incoming across the post-close and late-incoming lanes

Status: **static analysis complete, dynamic PoC not yet built.** Not reportable to Immunefi until a working PoC exists.

## Object

An inter-channel incoming that was **imported into the channel fund but not allocated to a slot**:

- import (`src/circuits/channel/state_update_verifier.rs:893-935`): `channel_fund.amounts[t] += A`,
  `unallocated_confirmed_incoming += A`, the accumulator absorbs `unapplied_incoming_leaf(tx_hash)`,
  and every slot/counter is bit-identical ("balances are untouched by the import").
- bundle-apply (`src/wallet_core.rs:2498-2499`, `4605-4635`): `slot += delta`, `unallocated -= A`.
  `receive_transfer_circuit.rs` does **not** constrain `unallocated_confirmed_incoming` — the decrease is
  a wallet-side state edit signed by the members, not a circuit constraint.

`close_circuit.rs:672-677` explicitly allows closing with `unallocated > 0` ("Unallocated incoming funds
may close: their IMUI leaves remain in signed H1").

## Two lanes that pay the same object

| | post-close | late-incoming |
| --- | --- | --- |
| entry point | `ChannelSettlementManager.submitPostCloseClaim` | `CloseFundingMaterializer.claimLateIncoming` |
| circuit | `post_close_claim_circuit` (statement version 2, requires accumulator inclusion) | `LateIncomingCircuit` = `ReceiveTransfer` + embedded version-3 `PostCloseClaim` binding (`q[57]==3`, `q[58..66]==transfer.aux_data`, `q[38..40]==amount`) |
| anchor | `finalizedSettledTxAccumulatorRoot` (immutable after close) | extended public state at `pi[41]`, `lateBalanceAnchorBlock <= pi[41] <= latestFinalizedBlockNumber` |
| nullifier | `keccak(IMCK, closeIntent, incomingTxHash, receiverPkG)` → `usedSharedNativeNullifiers` (set B) | `receive.update_private_state.nullifier` → `lateReceiveNullifierUsed[channelId]` (set A) |
| cap effect | `totalWithdrawn += A` (within `finalizedFund`) | `lateIncomingFundAmount += A` **and** `totalWithdrawn += A` |

Neither lane consults the other's set (`CloseFundingMaterializer.sol:482-525` vs
`ChannelSettlementManager.sol:1629-1652`), and the two identifiers live in different domains, so they can
never collide.

## Why the cap does not stop it

```
fund F already contains A (the import raised it); unallocated = A
post-close : totalWithdrawn = A        <= F
late       : cap = F + A, totalWithdrawn = 2A <= F + A   <=>   A <= F   (true)
```

The rollup is debited `F` (close materialization) + `A` (late credit) = `F + A` for a channel whose real
assets are `F`; the extra `A` comes out of other channels' escrow. Bounded by `totalEscrowed`, so it is
theft, not minting.

## Constructibility

- The late receive step may anchor at any finalized state containing the close state, so
  `pi[41] >= lateBalanceAnchorBlock` holds with the close block or any later block.
- `UpdatePublicState` admits `new == old`, so anchoring at the close block is legal.
- A transfer from a block `<=` the close block is in the close state's tx tree, and the sender's balance
  proof + spend proof are public block artifacts.

## Checks already run (all confirm the overlap)

1. The IMUI leaf is created by the **import**, not per-send — so the post-close object is exactly the
   imported-but-unallocated delta.
2. No lower bound ties the late anchor to a block after the close.
3. No mutable-consumption check: the post-close lane reads the manager's immutable finalized accumulator
   root; the late lane never touches the accumulator.
4. `creditLateIncoming` has no `unallocated` check.
5. The team's own `doc/tasks/phase-b-claims-threat-model.md` analyses double-claim **inside** the
   post-close lane only (nullifier #8) and predates the late lane; it contains no cross-lane argument.

## PoC plan

```
1. state: import a C2C transfer (fund += A, unallocated += A, accumulator <- IMUI(tx)), no bundle-apply
2. close + backing + materialize                      (cap = F, unallocated = A)
3. submitPostCloseClaim (version 2)                   -> payout A, set B
4. LateIncomingCircuit proof (receive + version 3)    -> claimLateIncoming -> payout A, set A
5. assert lateIncomingFundAmount == 2A and total payout == 2A
```

Existing fixtures: `src/circuits/balance/receive_transfer_circuit.rs:847`
(`late_incoming_composes_real_receive_and_recipient_binding`) and the `post_close_claim_circuit`
`test_fixture`. No combined fixture exists; the work is to make one state satisfy both witness sets.

## What would kill it

- A constraint tying the late receive step's amount to `unallocated_confirmed_incoming` (none found).
- An L1 check that the post-close nullifier set and the late nullifier set are consulted together (none found).
- A requirement that the late anchor block be strictly greater than the close block (none found).

## PoC RESULT (2026-12-08) — proof-level demonstration PASSED

Test: `src/circuits/balance/receive_transfer_circuit.rs::tests::late_incoming_composes_real_receive_and_recipient_binding`
(competition commit `8a126b95`, feature `authenticated-tail-receive`, release build).

Added assertions (test-only module, in-scope code untouched):
- the SAME `PostCloseClaimFullWitness` proves BOTH `PostCloseClaimCircuit::new()` (version-2 statement,
  with accumulator inclusion) and `PostCloseClaimCircuit::new_late_binding()` (version-3 statement);
- both proofs verify (`data.verify`), `q[57]` is 2 and 3 respectively;
- limbs 0..8 (closeIntentDigest), 8 (channel), 9 (incomingTxHash), 17 (receiverPkG), 25 (recipient),
  30 (sharedNativeNullifier), 38..40 (amount) and 56 (tokenIndex) are IDENTICAL across the two statements;
- the shared-native nullifier (limb 30..38) differs from the receive nullifier (late proof limb 42..50).

Result: `test result: ok. 1 passed; 0 failed; ... finished in 354.40s` on an x86_64 host.

Interpretation: the same (close, tx, amount, recipient) is provable in both L1 lanes, and the two lanes
key their replay guards on values that can never collide. Combined with the static L1 analysis (disjoint
mappings, cap admits 2A <= F + A), this is the double payment. Remaining work for an Immunefi-grade PoC:
a Foundry test that actually calls `submitPostCloseClaim` and `claimLateIncoming` against a manager and
asserts `lateIncomingFundAmount == 2A` plus two payouts (needs compact MLE proof fixtures for both lanes).

Independent confirmations: (a) a separate reviewer subagent returned OVERLAP POSSIBLE with file:line
evidence and no killing constraint; (b) claude-mythos-5-2, given the seven facts, returned OVERLAP.

## Foundry PoC (2026-12-08) — PASS

`contracts/test/PoC_DoubleClaim.t.sol::PoCDoubleClaimTest::test_sameIncomingIsPaidByBothLanes`
(`bash .agents/bin/forge-pinned test --match-path "test/PoC_DoubleClaim.t.sol" -vv`, Foundry 1.5.1):

```
[PASS] test_sameIncomingIsPaidByBothLanes() (gas: 501410)
Suite result: ok. 10 passed; 0 failed; 0 skipped
```

Harness: the repo's own `LateIncomingLifecycleTest` (production `ChannelSettlementManager` +
`CloseFundingMaterializer`, real escrow ledger, real `ChannelSettlementVerifier`; only the pinned MLE
adapters are the repo's `MockPinnedMleVerifierV2`, the same convention every existing test uses).

Sequence: one imported-but-unallocated incoming (amount A, token 0, recipient alice) →
`submitPostCloseClaim` with the version-2 PI vector (shared-native nullifier limb 30..38) → then
`claimLateIncoming` with the 59-limb vector for the SAME tx and amount (receive nullifier limb 42..50,
which the test asserts differs from the shared-native one).

Assertions that pass:
- `withdrawalCredits[0][alice]` grows by A after lane 1 and by 2A after lane 2;
- `lateIncomingFundAmount[0] == A` (the late lane raises the cap by the same amount);
- `totalWithdrawn[0] == 2A` for one incoming;
- the mock rollup's escrow is debited twice.

Together with the Rust proof-level PoC (both statements constructible from one witness), this is a
complete demonstration: the cryptographic statements exist AND the on-chain accounting pays twice.
