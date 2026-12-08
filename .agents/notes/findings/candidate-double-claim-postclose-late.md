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
|---|---|---|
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
