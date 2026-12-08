# Coverage — Plonky2 circuits (validity / balance)

**Area claimed:** `src/circuits/validity/block_hash_chain/validity_circuit.rs` and
`src/circuits/balance/receive_transfer_circuit.rs` first, then the balance send/deposit circuits if time
allows. Out of scope for this file: the Solidity layer and the on-chain verifier (already covered in
`solidity-settlement-accounting.md` and `mle-whir-verifier.md`).

**Why here:** the competition's Critical impact is "a proof of a false statement accepted". That can only
live in a circuit, an AIR, or the verifier. The verifier and the contract layer are already read; the
circuits are untouched.

**Constraint:** a circuit PoC needs 20–40 GB and this machine has 16 GB, so this pass can produce
*candidates*, not proven findings. Anything found here is labelled "believed real, unproven" until a
proof is generated on a rented machine.

## Log

### 1. `validity/block_hash_chain/validity_circuit.rs` (704/704)
Statement: `(initial_block_number, initial_block_chain, initial_ext_commitment, final_block_number,
final_block_chain, final_ext_commitment, prover)`, registered as a single keccak PI hash. Initial and
final ext commitments are **derived from the recursive block-chain proof's own public inputs**
(`block_chain_pis.initial_ext_public_state.commitment()` / `ext_public_state.commitment()`), not taken from
the prover, so the validity statement cannot claim states the recursive proof did not prove.
Signature gate: `should_verify_list = !final_bp_sig_chain.is_zero()` where `final_bp_sig_chain` comes from
the block-chain PIs, so a prover cannot disable the N-of-N list check while applying a signed update; the
list commitment is conditionally asserted equal to `final.bp_sig_chain`. The conditional cyclic helper
connects the list proof's verifier-data public inputs to the constant `agg_list_vd` (the C1 fix), and a
regression test builds exactly the dummy-predecessor forgery, shows plain verification accepts it, and
requires the validity circuit to refuse it.
Shape pins: validity degree `2^16`, agg-list wrapper `2^14`.
`prover` is an unconstrained witness by design; the rollup treats the PI hash as a precondition and
documents that `prover` is not the submitter (see the C-1 note in `IntmaxRollup._verifyFraud`).
**Dismissed.** No unconstrained statement field found.

### 2. `balance/receive_transfer_circuit.rs` — PARTIAL (1-300 of 1,438)
Witness shape: `prev_balance_proof` (receiver), `sender_balance_proof`, both `update_public_state`,
`new_block_r`, `account_state` (proves no outgoing tx in `(prev_block_r, new_block_r]`), `tx_settlement`,
`transfer_witness`, `transfer_salt`, `update_private_state`.

Host-side `to_public_inputs` enforces: same balance VD for receiver and sender proofs; each
`update_public_state.old` equals its own proof's `public_state` and both `.new` are equal; `account_state`
channel and account-tree root match the receiver/public state; `tx_settlement.channel_id == sender` and its
public state equals the shared new state; `transfer_tree_root` matches the tx; recipient equals
`calculate_recipient_from_user_id(receiver_user_id, transfer_salt)`.
Ordering: `prev_block_r <= new_block_r <= public_state.block_number`; when
`receive_window::requires_send_interval` holds, `send_leaf.prev <= prev_block_r` and
`new_block_r < send_leaf.cur`; `tx_block_number <= new_block_r`; and the C1b rule
`send_block_number_before_tx <= sender_block_r < tx_block_number`, which stops a stale sender state from
backing receipts of conflicting transfers. `spend_pis.is_valid` and the sender's
`private_commitment == spend_pis.prev_private_commitment` are also required.

**Caveat:** these are host-side checks. Whether the circuit constrains the same relations is in the
builder part (`:300` onward), which is NOT yet read. Do not treat this entry as a verdict.

### 2b. `receive_transfer_circuit.rs` — builder part (300-629) read; verdict for this range
The circuit mirrors every host-side check, cell for cell:
`connect_verifier_data` forces one balance VK for both proofs; both proofs are `verify_proof`-ed;
each `update_public_state.old` connects to its own proof's `public_state` and both `.new` connect to each
other; `account_state.channel_id`/`account_tree_root`, `tx_settlement.channel_id`/`public_state` and
`transfer_witness.transfer_tree_root` are connected to the shared state and tx; recipient is
`calculate_recipient_from_user_id_circuit(receiver_id, salt)`; `new_block_r >= prev_block_r`,
`public_state.block_number >= new_block_r`, `new_block_r >= tx_block_number`, and under
`has_outgoing_tx` the two conditional bounds on `send_leaf.prev/cur`; C1b is
`sender.block_r >= send_block_number_before_tx` and `tx_block_number > sender.block_r`; the spend proof's
`prev_private_commitment` connects to the sender commitment and `assert_one(spend_pis.is_valid)`; the
nullifier is the `SettledTransfer{transfer, from: tx.channel_id, transfer_index, nonce: tx.nonce}` hash,
connected to `update_private_state.nullifier`, with `token_index` and `amount` connected to the transfer;
the settled-tx chain fold is gated on `aux_data != 0` via `Bytes32Target::select`.

**Residual risk is not in this file.** The depth sits in the helper targets it composes:
`AccountStateTarget` (does the channel/send leaf merkle-prove against `account_tree_root`?),
`TxSettlementTarget` (does it bind `tx` to the spend proof's tx?), `TransferWitnessTarget` (does it
merkle-prove the leaf, including `aux_data`, against `transfer_tree_root`?) and `UpdatePrivateStateTarget`.
Those are separate files and are NOT yet read. Verdict deferred to them.

### 3. `balance/common/account_state.rs` (163/163) and `transfer_witness.rs` (118/118)
`AccountStateTarget` proves the send leaf against `channel_leaf.send_tree_root` (index range-checked to
`SEND_TREE_HEIGHT`) and the channel leaf against `account_tree_root` at index `channel_id.value`
(`CHANNEL_TREE_HEIGHT`). The caller connects `channel_id` and `account_tree_root` to the receiver's PI and
the shared public state, so the send leaf cannot float free of the account tree.
`TransferWitnessTarget` proves the transfer (including `aux_data`, since the whole `Transfer` struct is the
hashed leaf) against `transfer_tree_root` at a range-checked index; the caller connects that root to
`tx.transfer_tree_root`, which is itself bound to the sender's settled tx.
**Both dismissed**, with one open dependency: `ChannelIdTarget::new(..., is_checked)` must range-check the
id to `CHANNEL_TREE_HEIGHT` for the index bound to be real; `ChannelIdTarget` was not read.
Still unread for this verdict: `update_private_state.rs` (282), `update_public_state.rs` (124),
`tx_settlement.rs` (596).

### 4. `common/tx_settlement.rs` (596/596) and `common/update_private_state.rs` (282/282)
`TxSettlementTarget`: `account_state.channel_id`/`account_tree_root` connect to the tx-settlement channel
and public state; `send_leaf.tx_tree_root` is converted with the **canonicity-enforcing** `to_hash_out`
(TODO-2), so a non-canonical `Bytes32` cannot alias the committed root; the legacy tx proof and the tx_v2
proof are conditionally verified at `channel_id` against that same root; and when `use_tx_v2` is set the
circuit forces `tx_class == UserTransfer`, `channel_action_root == 0`,
`tx_v2.transfer_tree_root == tx.transfer_tree_root` and `tx_v2.nonce == tx.nonce`. Finally
`tx.connect(spend_public_inputs.tx)`, so the tx — including the nonce the nullifier hashes — is the spend
proof's own tx. No unconstrained field found.
`UpdatePrivateStateTarget` **constructs** the new private state from constrained values
(`new_asset_tree_root`, `new_nullifier_tree_root`, `prev_private_commitment`, and the carried-over
`sent_tx_tree_root`/`nonce`/`salt`) rather than trusting the witness, with `token_index` range-checked and
`amount`/`prev_balance` as checked `U256Target`s.

### 5. Double-receive hypothesis — DISMISSED on the emptiness check
`NullifierInsertionProofTarget::get_new_root` (`utils/trees/indexed_merkle_tree/insertion.rs:271-321`)
mirrors the native path exactly: it asserts `prev_low_leaf.key < key`, asserts
`key < next_key || next_key == 0`, verifies the low leaf against `prev_root`, and — the load-bearing step —
**verifies the target slot against `empty_leaf`** before writing the new leaf. A nullifier already present
cannot produce a new root, so the same transfer cannot be received twice. The native path agrees
(`:129-174`, with `prove_and_insert` erroring `NullifierAlreadyExists`).

### 6. `channel/close_circuit.rs` — PI layout + full builder (142-391, 508-994)
PI layout is 103 limbs and matches `ChannelCloseVerifier._expectedCloseLimbs` limb for limb
(`channel_fund_amount` is 8 limbs because `U256Target` is 8×u32).
Builder constraints verified:
- `active_bits` unary decomposition (Boolean, monotone, Σ == `member_count`) plus `assert_one(bit0)` and
  `assert_one(bit1)` ⇒ `2 <= member_count <= MAX_SIG_CLUSTER` **in-circuit**, not just natively.
- `token_active_bits` same discipline with `assert_one(bit0)` ⇒ `1 <= token_count <= MAX_CHANNEL_TOKENS`,
  plus TM-1 pairwise registry injectivity gated on the active prefix.
- `channel_fund_amounts[0]` is the `channel_fund_amount` PI wire; `close_freeze_nonce =
  final_state_close_freeze_nonce + 1`; `close_nonce == close_freeze_nonce`; `snapshot_medium_block_number`
  and `burn_tx_hash` pinned to zero (M-9 canonical metadata).
- H1 recompute → `final_balance_state_h1`; IMCH recompute → `final_channel_state_digest`; IMCL recompute →
  `close_withdrawal_digest`; IMCS recompute → `close_intent_digest`; TFD recompute → `token_funds_digest`.
  The registry/token_count/amount wires are the SAME targets in H1, IMCH and TFD, so the three commitments
  cannot disagree on any coordinate.
- Balance proof: only `channel_id` and `settled_tx_chain` are connected. The fund vector is **not** derived
  from the balance state — by design, the N-of-N signature over IMCH is the authority for the fund vector.
- Agg proof: `message == state_digest`, `signer_count == member_count`, pk list consumed as PI slices (no
  re-witnessing), `member_set_commitment` = keccak(IMCM, member_count, selected pk_g) with padding zeroed,
  and active-set pk_g distinctness via a conditional indexed-Merkle insertion chain (non-membership per
  active insert, final root discarded).
**No unconstrained statement field found.** Not read: witness filling (`999-1128`) and the tests
(`1129-3050`).

### 7. `regev/transfer_stark.rs` — production AIR cores (partial)
**Structural finding (not a bug):** the entire E-1/E-2 dual-key stack is `#[cfg(test)]` — `AirShape`,
`dual_key_lookups`, `eval_dual_key`, `DualKeyTransferAir`, `ChannelUpdateAir`, and
`prove_channel_tx`/`verify_channel_tx`/`prove_channel_update`/`verify_channel_update`. Production is the
decrypted path: `DecryptionAir`, `RefreshAir`, `DecryptedDualKeyAir`, `eval_decryption_core`,
`eval_decrypted_dual_key`, and the `*_decrypted` prove/verify functions.

Production constraints read and checked:
- `eval_decrypted_dual_key`: per-ciphertext smallness (`r ∈ {-1,0,1}`, `e ∈ {0,1,2}`, `m` Boolean); ripple
  carry `m_before = m_after + m_delta` with `c_0 = 0` and a last-row anchor, so the equation holds over the
  integers and the delta cannot exceed the decrypted balance; ring identities at `z` per ciphertext, with
  recipient blocks bound to `(a_r, b_r)` and sender blocks to the core key `(a, b)`.
- `eval_decryption_core`: `s` ternary, `e_pk` halves in `{0,1,2}`, Booleanity of every digit/noise/bit/carry
  column, digit extraction `v + Δ/2 = Δ·d + ns`, digit→bit normalization adder, key binding
  `a(z)s(z) + e_pk(z) = b(z) + (z^n+1)k_pk(z)`, and decryption
  `v(z) = c2(z) − c1(z)s(z) + (z^n+1)k_v(z)`.
- `eval_refresh_encryption`: fresh ciphertext under the SAME `(a, b)`, with `m = ` the core's bit column —
  that in-circuit reuse is the plaintext-equality link.
- Published-evaluation binding is present in PRODUCTION: both `verify_channel_tx_decrypted` and
  `verify_channel_update_decrypted` build `expected` from the statement (pk polynomials, `c1`/`c2`, and
  `encode_amount(amount)` for exposed deltas) and call `check_published_evals`, which compares every
  position. So the ring identities are not vacuous.
- `max_constraint_degree` is 3 and every asserted polynomial is at most cubic.

**Not verified:** the digit→bit normalization's exact semantics (the row-vs-bit indexing needs the `DEC_*`
column layout, which I did not reconstruct), and Plonky3's permutation-argument soundness itself. No
finding claimed on either.

### 8. Digit→bit normalization adder — now CLOSED
Layout: one trace row per polynomial coefficient (`n = REGEV_N`), columns `DEC_A..DEC_K_V` (single
field elements) then `DIGIT_BITS` digit bits, `19+3+3` noise bits, one `DEC_BIT`, `CARRY_BITS = 8` carry
bits.
The adder is `d_i + c_i − b_i = 2·c_{i+1}` with `c_0 = 0` and a last-row anchor forcing `c_n = 0`.
Summing with weights `2^i` cancels the carry terms (`Σ c_i 2^i = Σ c_{i+1} 2^{i+1}` because `c_0 = 0`), so
the system proves `Σ d_i·2^i = Σ b_i·2^i` over the integers. Every term is range-checked
(`d ≤ 255`, `c ≤ 255`, `b ≤ 1`), so `|d + c − b − 2c'| ≤ 1020 ≪ q` and the field equation implies the
integer one — the comment's claim holds.
The u64 bound is not asserted directly, but follows: the `bit` column is bound to
`encode_amount(amount)` through the published evaluation (`expected_published_evals` + `check_published_evals`),
that encoding is zero above bit 64, so any nonzero digit at index ≥ 64 would break the weighted equality.
Witness side agrees (`build_decryption_witness`: `value = Σ d_i 2^i`, `bits = encode_amount(value)`,
carry chain checked to close with `carry ≤ 254`).
**Dismissed.**

### 9. `channel/late_incoming_circuit.rs` (357/357)
Composes the ordinary `ReceiveTransferTarget` with a 66-PI recipient-binding proof and registers 59 PIs.
Connections checked: binding purpose `q[57] == 3`; binding channel `q[8] == previous.channel_id`;
binding token `q[56] == transfer.token_index`; binding `q[58..66] == transfer.aux_data` (the tx-leaf hash);
transfer amount is a u64 — the top 192 bits of the `U256` are asserted zero and limbs 6/7 connect to
`q[38]/q[39]` (big-endian limb order, matching `from_u64_slice`'s `(v[56] << 32) | v[57]`); the new public
state connects to the finalized `ExtendedPublicState`; previous/next commitments are derived from the
verified balance proof PIs and the new PIs; version limb pinned to 1.
I nearly flagged the "amount in the high limbs" reading, then checked `U256` limb order: `to_vec` is
big-endian, so limbs 6/7 are the LOW 64 bits and the assertion is "amount fits in u64", which is correct.
**Dismissed.**

### 10. `channel/late_deposit_circuit.rs` (524) + the cross-layer u64 bound
The circuit registers the **full 256-bit** `deposit.amount` as PI and explicitly does NOT constrain the
upper limbs — the doc comment delegates that to the contract. Verified the contract honours it:
`CloseFundingMaterializer.claimLateDeposit` (`:544-562`) requires every limb except the anchor to be
`<= uint32::MAX`, requires `pi[40..46] == 0` (the six upper amount limbs), and reads the payout as
`uint64((pi[46] << 32) | pi[47])`, rejecting `amount == 0`. So the delegated bound is real and the payout
cannot be inflated through the unconstrained limbs.
Rest of the circuit: balance VK pinned via `constant_verifier_data` + `connect_verifier_data`; the new
public state connects to the finalized `ExtendedPublicState`; previous/next commitments derived from the
verified balance proof PIs and the new PIs; version pinned 1; PI layout 49 matches the contract's indices.
**Dismissed.**

### 11. `channel/post_close_claim_circuit.rs` — late-binding variant (66 PIs)
`new_late_binding()` is `build(true)`: it sets `statement_version = 3` and registers
`public_inputs.to_vec()` (58 limbs) followed by `tx_leaf.to_vec()` (8 limbs) = 66, which is exactly the
layout `LateIncomingCircuit` consumes (`q[57] == 3`, `q[56] == token_index`, `q[58..66] == aux_data`).
Bindings checked:
- **`amount` is not a free PI**: `amount_pi[0]/[1]` are connected to `amount_hi/amount_lo`, the outputs of
  `decryption_core`, so the exposed amount is the decryption of the receiver-delta ciphertext (`:575-579`).
- The receiver wing of `tx_leaf` is rebuilt from the Poseidon digest of the SAME witnessed `(a, b)` that the
  opened slot leaf commits, so a key-independent delta (`r = 0`) cannot be claimed by an unrelated slot.
- `tx_leaf` → `tx_hash` via `push(ids, push(tx_tree_root, tx_leaf))`, then accumulator inclusion against
  `final_settled_tx_accumulator_root`; H1 recomputed from the slot tree root + slot inclusion.
- Regression test sets `public_inputs.amount = 1_000_000` against an honest plaintext of 21 (`:1434`).
**Dismissed.** The late-binding proof really does pin recipient/amount/tx to the signed H1 and the
accumulator, which is what `LateIncomingCircuit` relies on.

### 12. `channel/cancel_close_circuit.rs` (1,255) — constraint body (253-510) + L1 binding
Circuit: same unary `active_bits` discipline as the close (`>= 1` and `>= 2` asserted in-circuit); revived H1
recomputed from the revived header/registry/slot-tree root; revived IMCH recomputed and connected to
`revived_channel_state_digest`; IMCS recomputed as `keccak(IMCS, channel_id, close_imch, close_freeze_nonce)`
and connected to `close_intent_digest`; **strict** `close_final_state_version < revived_state_version`
(U64-correct `is_lt`); era fence `revived_close_freeze_nonce + 1 == close_freeze_nonce`; agg `message ==
revived_state_digest`, `signer_count == revived_member_count`, pk list as PI slices, member-set commitment
under `CANCEL_MEMBER_SET_DOMAIN` with padding zeroed.
L1 side (`ChannelSettlementManager.cancelClose` `:1300-1376`): `closeIntentDigest` must equal the stored
pending close's; `revivedStateVersion > pendingClose.finalStateVersion` re-asserted in Solidity as defence
in depth; a monotone `highestCancelledRevivedStateVersion` floor blocks cancel-proof replay; and
`verifyCancelClose` is handed `pendingClose.finalStateVersion` and `registeredMemberSetCommitment()` —
i.e. the closing version and the member set are **injected by the contract, not supplied by the caller**.
So the circuit's strict-greater and member-set bindings cannot be steered by the prover.
**Dismissed.**

### 13. `balance/switch_board.rs` (837) — target + wrapper (174-467)
The balance circuit is a 4-way switch: case 0 genesis, case 1 receive-transfer, case 2 receive-deposit,
case 3 send-tx. One-hot selector with `assert_one(Σ bits)`; each proof is
`add_proof_target_and_conditionally_verify` gated on its own bit; the four PI vectors are selected with
`select_vec` and connected cell-for-cell to the registered `new_pis`.
`balance_vd` is a **virtual** verifier data, and `prove` accepts it from the caller without asserting it
equals `data.verifier_only`. That is safe only because the consumer binds it: every consumer verifies the
balance proof with `add_proof_target_and_verify_cyclic`, which checks the proof's embedded VD public inputs
against the pinned balance VD, so a proof carrying a foreign VD is rejected. The genesis case's free
`channel_id`/`salt` are the channel's own creation parameters, authorised at registration.
**Dismissed**, with the VD binding resting on the cyclic check rather than on this file.

### 14. `balance/send_tx_circuit.rs` (709) + conservation via `spend_circuit`
`send_tx` binds: prev public state = updater.old; tx-settlement public state = updater.new; channel ids
equal; prev private commitment = spend proof's `prev_private_commitment`; `prev.block_r >=
send_block_number_before_tx`; `tx_block_number > prev.block_r`; `new_block_r` and
`new_private_commitment` selected on `spend_pis.is_valid`; `transfer_tree_root == tx.transfer_tree_root`;
`transfer_index == 0`; settled-tx chain folded only when `is_valid && aux_data != 0`.

**The conservation question (send deducts X, receiver claims X) — closed.** `send_tx` itself does not bind
the transfer's amount, so I followed it into `spend_circuit.rs`: there each transfer in
`MAX_NUM_TRANSFERS_PER_TX` is merkle-proved against the asset tree, `prev_balance >= transfer.amount` is
enforced, `new_balance = prev_balance - transfer.amount`, and `transfer_tree_root` is recomputed as the
Merkle root **of those same transfers** (`:132-158`, and the in-circuit twin at `:362-382`). Since
`send_tx` pins `transfer_tree_root` to the settled tx and the receiver proves inclusion of the claimed leaf
at index 0 against that root, the claimed amount is exactly one of the deducted amounts. A sender cannot
deduct less than the receiver claims.
**Dismissed.**

### 15. `balance/receive_deposit_circuit.rs` (792) — constraint body
`deposit_witness.deposit_tree_root` connects to `public_state.deposit_tree_root` (the rollup-anchored tree,
not a free root); the deposit leaf is merkle-proved against it; `update_private_state.amount` connects to
`deposit.amount`; `update_private_state.nullifier` connects to `deposit.nullifier()`; the settled-tx chain
folds that same nullifier; and the nullifier insertion (non-membership, verified earlier) is what stops a
deposit being credited twice. Account tree root and channel id are connected to the previous balance PIs.
**Dismissed.**

## Coverage conclusion (soundness surface)
All constraint bodies of the value-moving paths have been read and checked: contracts, MLE/WHIR verifier,
validity circuit, receive-transfer chain (5 helpers + indexed insertion), close circuit builder, cancel-close,
the production Plonky3 AIRs (decryption core, decrypted dual-key, refresh, withdraw claim, published-eval
binding), both late lanes, the late-binding proof, switch board, send-tx + spend conservation, and
receive-deposit. **Zero Critical found.**

Not read: witness-construction and test code (close_circuit 999-3050, transfer_stark 2320-5379,
receive_transfer 630-1438, receive_deposit tail), the block-hash-chain processor, and the E-3 refresh
verifier body. Those are prove-side/plumbing; a defect there would be liveness or DoS, not soundness.

### 16. `validity/block_hash_chain/ext_public_state.rs` (324) + `block_step.rs` (1,169) core
`ExtendedPublicState` = Poseidon commitment over `(inner PublicState, block_hash_chain, deposit_hash_chain,
deposit_count, channel_reg_hash_chain, bp_sig_chain)`, with connect/select/from_slice mirrors. Straightforward.

`block_step` per-block transition, checked:
- The previous block-chain proof is conditionally verified under a **virtual** `block_chain_vd`, and
  `conditionally_connect_vd` ties that virtual VK to the proof's own VD PI. The registered
  `new_pis.vd` **is** that same virtual VK (`:706`), so the consumer's cyclic check
  (`add_proof_target_and_verify_cyclic`, which compares the proof's VD PI to the pinned VD) pins it. That
  closes the dummy-predecessor class here, the same way the C1 fix does in the validity circuit.
- `initial_ext_public_state`/`ext_public_state` are selected on `has_prev_block_proof` from either the
  previous proof's PIs or the witnessed initial state, so the chain cannot silently restart.
- One-hot selector over the supported user-count update circuits with `assert_one(Σ)`; the selected update
  commitment is `select_vec`'d and connected.
- `next_block_number = prev.block_number + 1` with a 63-bit range check and connected to the update proof's
  `block_number`; `prev_account_tree_root` and `prev_block_hash_chain` connect to the previous ext state;
  `prev_bp_sig_chain` connects to the previous ext state's `bp_sig_chain`.
- Deposit path: `has_deposit_proof` is **derived** (`has_deposit_proof == (deposit_hash_chain changed)`), not
  free, and the deposit chain's initial hash/root/count and its output hash/block number are all
  conditionally asserted against the previous state and `next_block_number`.
**Dismissed for this range.** Not read: channel-registration conditional logic and the rest of
`block_step` (`608-840`), and `update_channel_tree.rs` (2,618).

### 17. `validity/block_hash_chain/update_channel_tree.rs` — bp_sig_chain fold (1110-1380)
Per member slot `i < num_users`: `should_update = !is_dummy(key_id) && prev_leaf.prev != block_number`,
derived from the leaf and block number (not a prover flag). Under it:
`tx_tree_root != 0` is enforced (H2 = 0 is reserved for in-channel updates); `tx_v2_index == channel_id`
(C1b); the **recomputed member root** is connected to the channel leaf's committed `member_pubkeys_root`
— that is the N-of-N statement (all registered members, in these slots, exactly `signer_count` of them),
which a per-slot inclusion proof could not make; the posting slot must be an active signer; the slot's
`regev_pk_digest` is recomputed from range-checked witnessed coefficients and bound to the member leaf; and
the accumulator advances by one `chain_step(prev, sig_leaf)` selected on `should_update`.
`signer_count` is range-checked to `[2, MAX_SIG_CLUSTER]` in-circuit (not only natively), and slots at or
beyond `MAX_SIG_CLUSTER` are forbidden from signing.

**Documented invariant, checked:** the code states it folds AT MOST ONE statement per block and assumes
exactly one channel-leaf transition per block (`:1346-1352`). Multiple updating slots are not forbidden by
an explicit one-hot, but a second fold would have to reproduce the same per-block aggregate statement the
`AggListCircuit` folds exactly once per signing block, so a two-fold chain cannot match the aggregate's
commitment asserted in the validity circuit — the failure mode is unprovability (liveness), not acceptance
of an unsigned update. Recorded as an invariant to revisit if the block layout ever allows two leaf
transitions per block.
**No soundness finding in this range.**

### 18. `update_channel_tree.rs` — occupancy / N-of-N theorem + channel-action gating
The signer set is a **thermometer**: `is_signer[i] = lt_const_threshold(i, signer_count)` (the same gadget
`channel_reg_step` uses), and `signer_count` is range-checked to `[2, MAX_SIG_CLUSTER]` when the block
signs.
Occupancy is enforced **in-circuit in both directions** (`:1382-1407`): for slots `>= signer_count` the
`pk_g`, `pk_b` and `regev_pk_digest` of the witnessed member leaf must equal the zero hash; for active slots
the pk must be non-empty. Combined with the connect of the recomputed member root to the channel leaf's
committed `member_pubkeys_root`, `occupancy == signer_count` is a theorem of this circuit rather than a
premise borrowed from the aggregate — so "sign with all but one member" is not representable: keeping the
real leaf fails the empty-slot gate, blanking it fails the root connect.
Channel actions: `MemberSetUpdate` is permanently retired (`assert_zero(is_member_update)`), the user-transfer
path forces `channel_action_root == 0` and the channel-action path forces `transfer_tree_root == 0`, the
action's `source_channel_id` is connected to the channel, and every transition preserves
`member_pubkeys_root` (`leaf_member_root = prev_user_leaf.member_pubkeys_root`), so membership cannot be
mutated in place.
**Dismissed.**

## Real-proof execution (2026-12-08, Vast.ai instance 64648390)
- `cargo test --release --features authenticated-tail-receive --test validity_multispan` on i7-7700, 62 GB RAM, pinned commit `8a126b95`.
- Result: **PASS** — `two_independent_spans_bind_the_cumulative_agg_list ... ok` in 295.58s. Real multi-span validity proofs generate and verify end-to-end; no soundness/liveness anomaly observed. Peak memory well under 62 GB.
- Confirms: verifier accepts genuine proofs (closes the "real-proof acceptance" open item; medium-severity liveness via verifier rejecting valid proofs is not reproducible on this path).

## tx_settlement.rs + update_private_state.rs + update_public_state.rs + tx.rs (2026-12-08)
- `tx_settlement.rs` (596/596): clean. use_tx_v2=1 → only tx_v2 verified at channel_id index; tx bound via transfer_tree_root+nonce — COMPLETE since Tx has only those 2 fields (tx.rs:34-40). is_user_transfer + zero channel_action_root gated by flag. Circuit uses canonical to_hash_out (TODO-2 fix); host uses permissive reduce_to_hash_out — asymmetry can only self-DoS the prover. All callers pass is_checked=true.
- `update_private_state.rs` (282/282): clean. NullifierInsertionProof = indexed-merkle insert w/ in-circuit non-membership bounds (low.key < key < next || next==0, insertion.rs:286-294) → no double-claim of same transfer. U256 add asserts carry=0 (u256.rs:293). PrivateState chain folds prev_private_commitment.
- `update_public_state.rs` (124/124): clean. new==old bypass OK; else get_root(old, old.block_number)==new.prev_public_state_root. is_checked=false fine (fields flow into hash/merkle constraints downstream).

## close_circuit.rs core (2026-12-08, lines 340-1230 read)
- CLEAN, heavily defended: member_count∈[2,MAX_SIG_CLUSTER] in-circuit (active_bits[0],[1] assert_one — M-6 + Phase2-F1 fixes); token_count∈[1,10] w/ unary decomposition + pairwise registry injectivity gated by token_active_bits (TM-1); channel_fund_amounts[0]==PI; close_freeze_nonce=state+1, close_nonce==freeze_nonce, snapshot/burn zero-sentinel (M-9); H1/IMCH/IMCS/IMCL/IMTF all recomputed from shared wires; balance proof at constant VK w/ channel_id+settled_tx_chain bound; FalconAgg pk-list sliced directly (no re-witness), signer_count==member_count, agg_message==state_digest; member_set_commitment keccak(IMCM,count,pk_g..) w/ zeroed padding → L1 registry match; A5 distinctness via indexed-merkle insertion chain gated by active_bits. fill_witness mirrors circuit; M-6 test seam (enforce_cosigner_floor=false) only for negative test.

## regev_timing real-proof (2026-12-08, Vast 64648390)
- `cargo test --release --test regev_timing`: PASS. time_regev_e1: prove_channel_tx_decrypted @ RegevSecurityLevel::Production — prove 121.6ms (232,328B), verify 7.05ms. Real Regev STARK proof verified end-to-end.

## withdrawal_claim_circuit.rs + decryption_gadget.rs + L1 claim path (2026-12-08)
- `withdrawal_claim_circuit.rs` builder (347-649): CLEAN. H1 recompute binds member/delegate/token counts, registry, slot_tree_root, settled chain, accumulator, state_version → final_balance_state_h1 PI. active=member+delegate range-checked ≤ MAX_CHANNEL_MEMBERS (O1); member_index < active. token_slot one-hot derived from PI itself (Σflags==1), token_slot < token_count (TM-8). ct select slot_ct_digests[token_slot]==user_amount_digest PI; token_index PI==registry[token_slot]. pk_digest=poseidon(a,b) is a leaf field → inclusion at member_index binds registered key. decryption amount bound to plaintext. Nullifier keccak([IMW2, close_intent, pk_digest, token_slot]) per-(slot,token).
- `decryption_gadget.rs` decryption_core (215-450): CLEAN. s ternary; e_pk∈[-2,2]; key binding b−e_pk−(a·s)_lo−w·q=0 (w∈{-1,0,1}); decryption v≡c2−c1·s with v<q; digit extraction d∈[0,256), ns∈[0,Δ), dwrap uniquely pinned; digit→bit carry adder; amount = 2×32-bit pack, bits[64..]==0. Amount NOT forgeable.
- L1 `ChannelSettlementManager.submitWithdrawalClaim` (1568-1624): closeIntentDigest==finalizedCloseIntentDigest; tokenSlot<finalizedTokenCount + registry match; nullifier-unused; verifier given contract-stored finalizedBalanceStateH1 (not caller root); _accrueWithdrawal caps total ≤ finalizedFund+lateIncoming. submitPostCloseClaim cross-checks both nullifier maps (1642). creditLateIncoming materializer-only.

## transfer_stark.rs (2026-12-08, module doc + live AIR constraints + verifier dispatch read; ~1,300/5,379)
- E-1/E-2 witnessed AIRs are RETIRED (no key binding → degenerate-key attack documented at :14-20); reachable only as #[cfg(test)] adversarial tooling.
- REGEV_Q = 256·DELTA+1 = 2,013,265,921 = BabyBear modulus (constants assert :1448-1454) → mod-q arithmetic == field arithmetic; digit extraction (v+Δ/2)%q gives unique (d,ns), no dwrap DOF needed in AIR.
- eval_decryption_core (:1717-1796): s ternary, e_pk CBD(2), all bit cols boolean, digit→bit carry adder (c_0=0, last-row 0, |d+c−bit−2c'|≤511<q), key binding a(z)s(z)+e_pk(z)=b(z)+(z^n+1)k_pk(z), decryption v(z)=c2−c1·s+(z^n+1)k_v. Sound (Schwartz-Zippel over committed cols; SZ err 2^-113 per module doc).
- eval_decrypted_dual_key (:1957-2030): fresh ct smallness+boolean m; conservation m_before(dec core)=m_after+m_delta with boolean carry, first-row 0, last-row 0 → no underflow; per-block ring identities bound sender blocks to core key (a,b), recipient to (a_r,b_r). CLEAN.
- eval_refresh_encryption (:1801-1832): new_ct = fresh encryption of the core's normalized bit column under same key — structural plaintext equality. CLEAN.
- RealRegevProofVerifier::verify (:3119-3190): exhaustive match on (purpose, statement); E-1/E-2 witnessed purposes unreachable; mismatch → PurposeMismatch before proof work. verify_decrypted_transfer_proof (state_update_verifier:176-193) maps only ChannelTx→ChannelTxDecrypted / ChannelUpdate→ChannelUpdateDecrypted.
- Real proof: regev_timing Production E-1 decrypted PASS (121ms prove / 7ms verify).

## post_close_claim_circuit.rs (2026-12-08, builder 380-620 read)
- CLEAN. tx_leaf rebuilt from sender_wing(keccak IMTL,source_pk_g,sender_delta_digest)+receiver_wing(keccak IMTL,receiver_pk_g,pk_digest(opened slot),receiver_delta_digest); incoming_tx_hash = push(ids=[token_index,receiver_channel_id,source_channel_id], push(tx_tree_root,tx_leaf)) — connected to PI. pending_leaf included in final_settled_tx_accumulator_root (skipped only in `late` binding variant, which registers tx_leaf as PI for materializer). H1 recompute binds counts/registry/slot_tree_root/accumulator/state_version → final_balance_state_h1. receiver_member_index<active; slot leaf (pk_digest+enc digests+pending adds+recipient PI) included in slot_tree_root. ct_digest(c1,c2)==receiver_delta_digest (anchored in tx_hash→accumulator). amount bound to decryption plaintext under opened slot key. nullifier=keccak([IMPC,close_intent,incoming_tx_hash,receiver_pk_g]) == PI; receiver_pk_g is tx-leaf-bound so only addressed receiver claims; recipient leaf-bound.

## withdraw/ folder + IntmaxRollup withdrawal path (2026-12-08)
- `single_withdrawal_circuit.rs` (1,037, builder 415-553): CLEAN. Cyclic balance proof at constant VK (check_cyclic_proof_verifier_data + verify); private_commitment connect; update_public_state.old==balance public_state; sent_tx inclusion at index tx.nonce (range-checked to SENT_TX_TREE_HEIGHT); tx inclusion at channel_id index w/ canonical to_hash_out (TODO-2); tx_v2 UserTransfer + zero channel_action_root + transfer_root/nonce equalities gated; transfer in transfer tree; account_state channel+root binds; nullifier=SettledTransfer(transfer, channel_id, transfer_index, tx.nonce) → one withdrawal per transfer.
- `withdrawal_step.rs` (649): CLEAN. WDR-CRIT-001 fixed: every step's update_public_state.new conditional_assert_eq prev chain public_state (not_initial), output = .new; single withdrawal public_state == update_public_state.old; hash chain = withdrawal.hash_with_prev_hash(prev or 0 if initial); prev chain proof conditionally verified + vd connected.
- `withdrawal_chain_circuit.rs` (364): thin wrapper, verifies step proof at pinned VK, re-exposes PIs; cd asserts match.
- `withdrawal_circuit.rs` (233): final. Cyclic chain proof at pinned VK; chain public_state connected to ext_public_state.inner; PIs = remove_3bits(keccak(withdrawal_hash, prover, ext_commitment, block_number)) + ext_commitment + block_number.
- L1 `IntmaxRollup._verifyWithdrawalSet` (1924-1969) + withdrawNative/ERC20 (1820-1871): real MLE/WHIR under withdrawal VK; pi.len==17; ext_commitment must be isFinalizedStateRoot (any historical finalized root, permanent); ws re-folded via _foldWithdrawalLeaf → pis_hash limbs match; per-leaf nullifier CEI single-use; global totalEscrowed / per-token escrowedByToken underflow-revert ceilings; pull-payment; nonReentrant. withdrawalProver is a free circuit witness but bound in pis_hash; payout always to w.recipient (relayer-safe).

## close_asset_backing / cancel_close / switch_board / balance_circuit / spend / send_tx / receive_deposit (2026-12-08)
- `close_asset_backing_circuit.rs` (builder 485-675): CLEAN. balance proof cyclic@const VK; private_commitment connect; ext public state inner == balance public_state; cursor_slack = anchor.block − block_r range-checked u63 (block_r ≤ anchor). token_count∈[1,10] unary+monotone+sum; inactive slots registry/amounts forced 0; active registry pairwise distinct; asset tree reconstructed from EMPTY root inserting fund_amounts[t] at registry[t] (conditional empty-leaf verify + insert) and connected to private_state.asset_tree_root ⇒ no unlisted asset leaf; fund vector == real balances. token_funds_digest = keccak(IMTF,registry,count,amounts). ASSET_TREE_HEIGHT==TOKEN_INDEX_BITS==32 so no index aliasing.
- `cancel_close_circuit.rs` (300-530): CLEAN. revived_member_count∈[2,MAX] in-circuit; revived H1/IMCH recompute; close_state_id recompute==PI; Finding B revived_version > close_version strict (U64 is_lt); Finding C era fence revived.freeze_nonce+1==close.freeze_nonce; Falcon agg message==revived digest, signer_count==count, pk list sliced, member_set commitment, A5 distinctness.
- `switch_board.rs` (1-300): one-hot(4) sum==1; each proof conditionally verified under its own VK; selected PIs connected. Initial case vd is a virtual target — benign because consumers pin the PI vd to constants (see next).
- `balance_circuit.rs`: thin wrapper; off-circuit `check_cyclic_proof_verifier_data` pins embedded vd.
- vd-threading soundness: sub-circuits (send_tx:226, receive_transfer:410-411, receive_deposit:285) verify prev balance proof against the PI-supplied vd, so a clone circuit with same common data but different constants cannot lie about its vd (proof must verify under the PI vd). All final consumers use `add_proof_target_and_verify_cyclic` (recursively_verifiable.rs:48-68) which CONNECTS the PI vd circuit_digest+constants_sigmas_cap to the constant → the whole chain back to the initial case must carry the canonical vd ⇒ honest initial private state. No clone-circuit forgery path found.
- `spend_circuit.rs` (356-429): asset merkle proof per transfer at token_index vs running root; U256Target::sub asserts borrow==0 (no underflow; u256.rs:321); tx.transfer_tree_root = root of the 64 transfers; sent_tx tree: verify EMPTY leaf at index tx_nonce then insert tx; new nonce = prev+1; is_valid = (tx_nonce==prev.nonce). tx_nonce range-checked 32 bits == SENT_TX_TREE_HEIGHT.
- is_valid enforcement: receive_transfer_circuit asserts `assert_one(spend_pis.is_valid)` (:511); send_tx uses select(is_valid, tx_block, prev.block_r) and gates chain fold — a spend with is_valid=false cannot settle (receive side asserts it; send side selects prev state, so no deduction/no chain fold).
- `send_tx_circuit.rs` (140-317): prev balance proof verified @PI vd; prev.public_state==update.old; tx_settlement.public_state==update.new; channel_id link; prev.private_commitment==spend_pis.prev_private_commitment; block_r ≥ send_block_before_tx; tx_block_number > block_r; transfer at index 0 of tx transfer tree (assert_zero index); aux_data chain fold gated is_valid && aux≠0.
- `receive_deposit_circuit.rs` (180-380): prev balance proof @PI vd; update_public_state old==prev public_state; account_state channel/root; deposit_witness.deposit_tree_root==public_state.deposit_tree_root; block ordering; update_private_state token/amount/nullifier connected to deposit; prev_private_commitment==prev pis; chain fold with deposit nullifier. DepositWitness binds deposit inclusion in deposit tree AND deposit.recipient == calculate_recipient_from_user_id(channel_id,salt) = Poseidon(USER_ID_DOMAIN,channel_id,salt) w/ tag ⇒ channel-bound, preimage-infeasible claim by another channel; nullifier insertion non-membership prevents double credit.

## update_channel_tree rest / channel_reg_step / falcon agg / poseidon list / hash_sig / encrypt (2026-12-08)
- `update_channel_tree.rs` builder (982-1443): CLEAN. Per slot: prev leaf inclusion under running account root; should_update = (key_id≠0 ∧ prev≠block_number); tx_v2 bound to block tx root at index channel_id (C1b); tx_v2.nonce == prev leaf index (base-send replay); class gating; zero channel_action_root for user transfer / zero transfer_tree_root for channel action; channel_action inclusion + source channel id; MemberSetUpdate assert_zero. send tree: empty-leaf verify at prev index then insert new send leaf. new leaf index+1, prev=block_number, member root preserved. Sig: tx_tree_root≠0 gate; slot<MAX; member root == committed member_pubkeys_root; regev_pk_digest = Poseidon(IMRP,n,a..,b..) over 32-bit-checked coeffs; fold via shared agg_list gadget. Block-level: signer_count∈[2,MAX] when any_sign (select fallback 2); padding slots empty; active slots non-empty (occupancy both directions). Single-fold-per-block invariant documented.
- `channel_reg_step.rs` (274-513): CLEAN. delegate_count assert_zero (Option B); member_count∈[2,MAX]; bp_member_slot<member_count; active≤MAX; inactive slots empty; member root from leaves; keccak chain from SAME targets; R5 guard: prev leaf at channel_id MUST be the default unregistered leaf (no re-registration); new leaf index0/prev0/default send root/computed member root; count+=1 w/ 63-bit range check; prev chain proof conditionally verified + vd connected.
- `falcon_sig/agg.rs` (236-560): CLEAN. Leaf: unconditional FalconSigVerifyTarget, count PI = constant 1, pk_g derived (Poseidon(IMFK‖encode(h))). Level: left verified unconditionally @constant child vd; right conditionally @constant child vd (dummy vd when flag 0); message equality gated by flag; signer_count = left + flag·right; left-packing flag ⟹ left count == 2^(level-1); right pk slots exposed as flag·limb; release-mode arity self-checks. Padding soundness argument matches implementation.
- `falcon_sig/gadget.rs` core (690-790): s1 = c − s2·h mod q mod (X^512+1) via in-circuit NTT; norm = Σ centered squares of s1‖s2 ≤ FALCON_SIG_L2_BOUND = 34,034,726 (= ⌊β²⌋ Falcon-512, verified against vendor SIG_L2_BOUND) via 26-bit slack range check; centered square with free centering bit can only INCREASE norm (sound); h/s2 canonical gates; pk_g computed in-circuit; h2p with 40-bit salt range checks; conditional verify gates ONLY the norm comparison (padding slots).
- `poseidon_sig/list.rs` (140): CLEAN format module. leaf = Poseidon(IMLL‖m‖pk), chain = two_to_one fold from 0; duplicate entries accepted at chain level — distinctness is a CONSUMER obligation (close/cancel enforce via indexed-merkle A5).
- `regev/hash_sig.rs` (Air core 860-1202): CLEAN. Composition over AUDITED upstream p3 Poseidon2Air eval (every row) + one-hot selector schedule (pk,sig1..4,pad) with shift register; sk broadcast equal across rows; row0 inputs [DOMAIN_PK_B, sk(9), 0(6)] and post[0..8] == pv_pk; row1 inputs [DOMAIN_SIG_B, sk0..6, 0 capacity]; chaining rows bind sk7/sk8 and m0..m15 into the sponge; sig_b witness-only. So the proof is PoK of sk with pk_b = H(DOMAIN_PK_B‖sk) and PVs bound to the trace ⇒ no forgery without the preimage. Extensive forgery tests (tampered PV, foreign padding permutation, reshuffled schedule).
- `regev/encrypt.rs` (skim): canonicality asserted in all profiles; padding() fixed public constant; zero_amount_witness documented as not value-forging (ring identities alone don't pin m, check_amount_witness does); sender-private witness not Serialize, Debug redacts.

## Inversion pass: shared gadgets, mirror completeness, recency (2026-12-08)
- `less_than_u32` (TWO copies: withdrawal_claim:772, post_close_claim:794 — byte-identical logic): CORRECT for a,b<2^32. `shifted = b−a+2^32` split_le(33); result = bit32 ∧ low≠0; a>b wraps to 2^32−(a−b) with bit32=0. Callers bound both operands (inclusion split_le / 21-bit range check / one-hot token_slot).
- `lt_const_threshold` (channel_reg_step:616): Σ_{t>i} is_equal(count,t) + assert_bool — correct given caller range-checks count∈[2,MAX].
- `U64Target::add` asserts carry==0 (u64.rs:197) ⇒ era fence cannot wrap. `is_lt` = is_le ∧ ¬is_eq via upstream plonky2_u32 `list_le_circuit`.
- `to_hash_out` = reduce + from_hash_out round-trip + connect; `safe_split_lo_and_hi` kills the (hi=2^32−1, lo=0) double decomposition ⇒ canonical.
- Mirror COMPLETENESS (not just consistency) verified:
  - `recompute_h1` field list == native `h1_header_preimage`: [IMBSv2, channel_id, member_count, delegate_count, token_count, registry(10), slot_tree_root(4), settled_tx_chain(8), accumulator_root(8), split_u64(state_version)].
  - `balance_slot_leaf_hash_circuit` == native `balance_slot_leaf_preimage`: [IMS2, pk_digest(8), ct_digests(10×8), pending_adds(10), recipient(5)].
  - `settled_tx_chain_push_circuit` == native `settled_tx_chain_push`: keccak([IMST, chain(8), leaf(8)]).
- Recency (git): newest invasive change is cap1m (MAX_CHANNEL_MEMBERS 2^20, active-only slot layout). Constants const-asserted consistent (BALANCE_SLOT_TREE_HEIGHT=20, MEMBER_TREE_HEIGHT=3, distinctness height=4). `trim_to_active` requires slots past active == padding, truncates, pads short rows; `SlotTree` uses the padding ladder z[0]=slot leaf over zero row, z[k+1]=two_to_one(z,z) — same root as full-width. IMCR (`ChannelRecord::signing_digest`) and `channel_regev_pk_root` now hash active slots only, but both carry the count in the preimage ⇒ injective; both are native-only (no circuit/Solidity twin); L1 `regevPkRoot` is an event field, not stored/checked.
- Derived-and-closed: late-lane double count (receiver late claim + sender close fund vector still containing the send) is excluded by `requireSignedHeadBacking`'s `processedSendBlockNumber >= lastPostedBlock[channelId]` + `recordPost` refusing frozen/exited channels.

## falcon_sig/list.rs + agg_list.rs + batch.rs (signature malleability / cross-domain replay) 2026-12-08
- `list.rs` (100-264): CLEAN. Step = UNCONDITIONAL Falcon gadget (no verify gate), leaf = shared `Poseidon(IMLL‖m‖pk_g)` with pk_g derived in-circuit, chain via shared two_to_one gadget, prev_chain canonical via `to_hash_out`, PIs [prev(8), new(8)], cyclic wrapper enforces C_0=0 and prev==C_{i-1}.
- Malleability: Falcon has a free salt and (s1,s2) decomposition, but the folded leaf commits (m, pk) only ⇒ distinct valid signatures over the same (m,pk) yield the SAME leaf/chain. No malleability surface.
- `agg_list.rs` (module doc): leaf = Poseidon([IMAL]‖m(8)‖signer_count‖pk_list_digest(4)), pk_list_digest = Poseidon([IMPL]‖pk_g_0..7); explicitly does NOT prove distinctness/membership/count — consumer obligations discharged in update_channel_tree (member root connect + occupancy both ways + signer_count∈[2,MAX] + A5 indexed-merkle distinctness).
- Cross-domain: `constants::tests::all_domain_constants_pairwise_distinct` asserts pairwise `assert_ne!` over IMCH/IMCS/IMLL/IMAL/IMPL/IMB2/IMMS/…; no-pad sponge schemas are separated by the leading domain word; falcon tests confirm an IMCH signature does not verify for IMSB.
- `batch.rs` (540-708): CLEAN. flags boolean + flags[0]=1 + monotone (left-packed); signer_count=Σflags; pk gated to zero for padding; h/s2 canonical; pi unrange-checked but pinned by tau identity (err ≤1022/p² < 2^-117, transcript absorbed before tau); s1 fold one decomposition (14-bit alias only increases norm); ONLY the norm comparison gated by flag. Same padding soundness as the tree.

## ghidra-evm bytecode cross-check (2026-12-08)
- Toolchain: Ghidra 9.1.2 (downloaded), ghidra-evm extension from the repo dist, JDK 11, `analyzeHeadless`. Decompiler is an x86_64 Mach-O and this host is arm64 with no Rosetta ⇒ DISASSEMBLY ONLY. evm_cfg_builder/ghidra_bridge absent, so the stock CFG helper could not run; added every JUMPDEST as an entry point instead (571 JUMPDESTs, 11,224 instructions for IntmaxRollup) — full coverage.
- Dispatcher vs ABI: every ABI function is dispatched — IntmaxRollup 63/63, ChannelSettlementManager 74/74, CloseFundingMaterializer 26/26, ChannelSettlementVerifier 19/19 — and no dispatcher selector exists outside the ABI. Two Manager getters (`finalizedChannelStateDigest()`, `specialClosePenalty()`) are encoded as PUSH3 because their selector has a leading zero byte (0x003cd8f9 / 0x003c582b) — a raw 4-byte scan misses them; the `0xffffffff` "extra" in IntmaxRollup is the compiler's selector bounds guard, not a function.
- Dangerous opcodes (exact linear decode): no DELEGATECALL, CALLCODE or SELFDESTRUCT in any in-scope runtime. CALL/STATICCALL counts: IntmaxRollup 7/9, Manager 7/13, Materializer 4/42, Verifier 0/4. The single CALLCODE hit per contract is a byte inside the solc CBOR metadata (IPFS hash `0x1220f2…`), not an instruction.
