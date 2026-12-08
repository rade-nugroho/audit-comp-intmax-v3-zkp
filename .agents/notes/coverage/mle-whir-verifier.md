# Coverage — on-chain MLE/WHIR verifier (`mle/contracts/src`)

**Area claimed:** `PinnedMleVerifierV2`, `CompactMleProofV2`, `TranscriptV2`, and the WHIR/outer
verification entry points they drive. In scope per the competition: `PinnedMleVerifierV2`,
`MleVerifierV2` and the contracts they import, including the generated constant files. The legacy V1
contracts are out of scope and not reviewed.

**Files:** `contracts/lib/polygon-plonky2/mle/contracts/src/`.
**Toolchain:** `bash ../.agents/bin/forge-pinned` from `mle/contracts` (1.5.1, `--offline` not required
here; the submodule has its own forge-std).

**Approach:** guards and decoders first (cheap, no prover), then the arithmetic paths where a crafted
proof could reach acceptance. Anything needing a generated proof is out of reach on this machine; say so
rather than claim it.

## Log

### 1. `PinnedMleVerifierV2` constructor guards — `src/PinnedMleVerifierV2.sol:56-99`
Checks: core is a contract; `core.allowedChainId()` non-zero and equal to `block.chainid`; WHIR digest
equals `core.whirParametersDigest()`; circuit digest recomputed through `CircuitConfigV2.digest` and
compared to `core.circuitConfigDigest()`; all three prover-derived point arrays must be empty;
`_configLength` pinned to the exact `abi.encode(config_)` length; store code length re-checked.
**Dismissed.** A configuration cannot be swapped for a weaker one, and the same config bytes are
re-verified against the core on every call by `verificationConfigDigest` inside the core.

### 2. Configuration store — `:275-299`
Checks: init code returns `0x00 || encodedConfig`; `create` address non-zero; `code.length == length + 1`;
every load re-checks `code.length` and copies from offset 1.
**Dismissed.** Code is immutable in practice (no mutator, no selfdestruct path in the store), and the
length pin prevents a shortened or extended store from decoding as a different configuration.

### 3. Chain guard placement — `:105,116,131,147,215`
Checks: `verify`, `verifyCompact`, `verifyCompactPublicInputs` revert on a foreign chain **before** any
storage-to-memory expansion; `fraudVerdictCompact` and `fraudVerdictEncoded` return `UNEVALUABLE`
instead of reverting.
**Dismissed.** No path executes the verifier as an alternate environment on another chain.

### 4. Compact public-input read — `:305-322`
Checks: fixed offset 52; eight bytes read big-endian then fully byte-reversed to little-endian; reads
past the end of a short buffer yield zero rather than reverting.
**Dismissed.** Offset 52 is exactly the decoder header size: magic 8 + version 8 + constituentWidth 4 +
circuitDigest 4×8 = 52 (`CompactMleProofV2.sol:72-84`). Both consumers (`verifyCompactPublicInputs`,
`compactFraudVerdictBody`) read the vector only after, or only use it if, the core accepted the same
bytes, so a short-buffer zero cannot be mistaken for an authenticated value.

### 5. Fraud classification — `:142-193`, `:210-258`
Checks: only an exact four-byte `InvalidMleProof()` convicts; a decoder allocation panic is INVALID; an
empty revert or a gas-starved run is never INVALID; `STARVED` is tested after the selector, not before;
`compactFraudVerdictBody` is `address(this)`-only.
**Dismissed.** The selector-first ordering is what prevents a completed rejection from being reported as
STARVED near the budget edge (`test_compactFraudVerdictGasFloorNeverTurnsExhaustionIntoInvalid`).

### 6. Hypothesis: can a fraud caller convict an honest producer with bytes that panic the decoder?
**Dismissed.** `IntmaxRollup._verifyFraud` precondition 1 requires
`kzgVerifier.isProofDataAttested(submissionId, commitment, keccak256(proofBytes), proofBytes.length)`
(`contracts/src/IntmaxRollup.sol:2120-2122`). The classifier therefore only ever sees the producer's own
attested bytes, so a decoder panic on those bytes is a property of the submitted proof, not a
caller-chosen input. A PI-preimage mismatch returns `false` and never convicts (`:2173`).

### 7. Compact decoder strictness — `CompactMleProofV2.sol:59-112`
Checks: length between 8 and `MAX_COMPACT_PROOF_BYTES_V2`; magic; protocol version; constituent width
derived from the trusted circuit; every vector length derived from the circuit except the two opaque WHIR
streams (capped); exact consumption (`cursor.offset != encoded.length` reverts); canonical-limb checks
deferred only on the `decodeForCoreVerification` path, whose doc forbids consuming the proof without
calling the core.
**Dismissed.** No alias, tail, padding or optional field. The only deferred check is the duplicate
canonicality pass, and the core re-validates every limb before first use.

### 8. Adapter test evidence
```
$ cd mle/contracts && forge-pinned test --match-path test/PinnedMleVerifierV2.t.sol
Ran 10 tests ... Suite result: ok. 10 passed; 0 failed; 0 skipped
```
Includes `test_verifyAndFraudVerdictGuardTheChainBeforeExpansionOrDecoding`,
`test_compactFraudVerdictRequiresTheExactFourByteInvalidSelector`,
`test_compactFraudVerdictGasFloorNeverTurnsExhaustionIntoInvalid`,
`test_constructorPinsAndDeepCopiesTheCompleteConfiguration`,
`test_fraudVerdictRejectsMalformedTrailingAndOldVersionBytes`,
`test_productionAdapterHasNoLegacyVerificationBypassSelectors`.

## Not reviewed
- The arithmetic cores: `OuterLogupExt3Verifier.sol` (1,422), `spongefish/SpongefishWhirVerify.sol`
  (1,579), `Plonky2GateEvaluatorExt3.sol` (1,182), `PackedClaimExt3.sol` (405),
  `PoseidonGateExt3.sol` (544), `CosetInterpolationGateExt3.sol` (371). These are where a crafted proof
  would have to reach acceptance, and they cannot be validated without generated proofs.
- Real-proof acceptance on this machine (16 GB against a 20–40 GB requirement). Not attempted.
- The 7 Nov gas rewrite and 26 Nov proof-of-work change, which postdate every review of these files.

## Static pass on the arithmetic cores (partial)

### 9. Canonicality gate before all Yul arithmetic — `MleVerifierV2.sol:955-989`
Every Ext3 limb of every proof-supplied vector is compared `< p` (0xFFFFFFFF00000001) while being
flattened, and a failure reverts the exact `InvalidMleProof()` selector. `_requireCanonicalProof`
(`:881-915`) runs first and pins version, 4-limb circuit digest, PI count, preprocessed root, WHIR stream
caps, constituent width, every vector length and every round count/degree.
**Dismissed.** This is the precondition the `OuterLogupExt3Verifier` header claims for its lazy reduction
(operands `< 2^64`, sums `< 2^133`, one `mod` per output limb). Proof limbs cannot reach the Yul
arithmetic without passing it.

### 10. Outer entry canonicality — `OuterLogupExt3Verifier.sol:317-368`
`tau`, `point`, `gateEvaluation` and `finalClaim` are each `_checkCanonical`-ed before use, and the final
claim is compared with `GoldilocksExt3.eq` against the recomputed value.
**Dismissed.** Transcript squeezes and proof echoes are both canonicalized at the boundary.

### 11. WHIR domain validation — `spongefish/SpongefishWhirVerify.sol:231-240`
Checks: `codewordLength` is a non-zero power of two, `merkleDepth < 256`, `codewordLength == 2^merkleDepth`,
`cosetSize` and `numCosets` non-zero, `codewordLength % cosetSize == 0`,
`codewordLength / cosetSize == numCosets`, `domainGenerator != 0`.
**Dismissed.** The row/column split at `:1228-1230` relies on `idx < codewordLength` and
`cosetSize * numCosets == codewordLength`, both established here.

### 12. Not completed
The line-by-line algebra of the coupled sumchecks, WHIR folding and Merkle authentication, the gate
evaluators (`PoseidonGateExt3`, `CosetInterpolationGateExt3`, `Plonky2GateEvaluatorExt3`) and the
`PackedClaimExt3` fold math were **not** read in full. What is recorded above are the boundary
conditions those files rely on, not a verification of their internals.

### 13. `PackedClaimExt3.sol` (405 lines, read in full)
Fold is `even + r * (odd - even)` over Fp3 = Fp[θ]/(θ³−2). Verified the Ext3 product formulas:
`c0 = a0b0 + 2(a1b2+a2b1)`, `c1 = a0b1+a1b0+2a2b2`, `c2 = a0b2+a1b1+a2b0` — the code matches in both the
`mulmod/addmod` path (`_foldFlat`) and the raw-`mul`-then-`mod` path (`_foldInPlace`). Zero-padding of the
odd tail is handled by `d = p − even` (yielding `even·(1−r)`), which is correct for a table padded with
zeros to `2^indexBits`. Bounds: `values.length ≤ width ≤ capacity`, and `3*count > scratch.length` reverts,
so the in-place write never leaves the buffer. `_widthShape` caps at 160 → capacity 256, indexBits 8.
`evaluations[5]` is the canonical zero and the mask is `0x1f`, matching the six-cell statement.
**Dismissed.** No path lets a caller supply non-canonical limbs (every vector is `_validateCanonical`-ed
before arithmetic) or a mismatched index-point length.

### 14. `CosetInterpolationGateExt3.sol` (371 lines, read in full)
Wire layout `7 + 2N + 4m` and constraint count `4 + 4m` match the documented Plonky2 gate. Checked the
interpolation recurrence against the stated Rust semantics: `n0 = evaluation·term`,
`n1 = weighted·product`, `evaluation = n0+n1`, `n0 = product·term`, `product = n0` (the `q2mul`
destination is the **third** argument; my first read had it backwards and was wrong). `q2mul` performs
every load before its first store, so the `o`/`a` aliasing at that call site is safe. Quadratic-extension
product uses Karatsuba with `t² = 7` and `c1 = m2 − m0 − m1`, a ring identity. Domain/weight tables are
length-checked (`8*points`), index reads stay `< points`, and `INNER_EXTENSION_NONRESIDUE == 7` is
asserted because the assembly hard-codes 7.
**Dismissed**, with one latent footgun noted: `_validateLayout` computes `m = (N−2)/(degree−1)` without a
divisibility check. Plonky2's builder guarantees it, and `degree` comes from the pinned circuit config,
not the proof, so it is not attacker-reachable.

### 15. `PoseidonGateExt3.sol` (544 lines, read in full)
Verified: Fp3 square identities (`c0=a0²+4a1a2`, `c1=2(a0a1+a2²)`, `c2=2a0a2+a1²`) against θ³=2;
`pow7` = x·x²·x⁴; constraint count arithmetic 1(swap) + 4(delta) + 36(half-0 wires) + 22(partial) +
48(half-1 wires) + 12(output) = 123, and `_outputConstraints` asserts `next + 12 == 123`. Wire indices
line up: half-0 consumes 29,41,53; partial starts at 65 and advances 22; half-1 consumes 87..135 =
`POSEIDON_WIRES`. Partial MDS uses `CIRC[0]+DIAG[0] = 17+8 = 25` on state[0], row stride 88 bytes for the
11×11 initial matrix, and 11 rows for state[1..11]. Round-constant tables advance 96 bytes per full round
and 8 per partial round, matching the documented table shapes.
**Dismissed.** All arithmetic operates on canonical limbs; the only unreduced sums are bounded
multiples of canonical products and are reduced once per output limb.

### 16. `Plonky2GateEvaluatorExt3.sol` (1,182 lines; dispatch + aggregation read, gate bodies partly skimmed)
Gate table validation (`_validateConfiguration`, `_validateGate`, `_gateBounds`) pins, per gate id, the
exact constraint count, required wires and required local constants, and enforces
`unfilteredDegree + filterDegree <= quotientDegreeFactor + 1`. Selector index, group range and row index
are all bounds-checked, and a zero filter short-circuits the expensive bodies.

**Aggregation order (the one real risk here) — dismissed.** `horner` starts at `c[count-1]` and folds
downward with `r = r·α + c[k]`, which evaluates to `Σ_j α^j c[j]` (verified by hand for count=3), and
`accumulate` adds `filter_g ·` that per gate. The total is therefore
`Σ_j α^j · (Σ_g filter_g c_g[j])`, exactly the Rust canonical form in
`gate_ext3.rs::aggregate_gate_constraints_ext3` (which does `power = 1; combined += power*c; power *= α`)
applied to `evaluate_gate_constraints_ext3_validated`'s per-slot cross-gate accumulation. My first read
assumed a reversed exponent; the hand evaluation shows it is not.

**Not line-by-line:** the 14 gate bodies between `:599` and `:1070` (arithmetic, arithmetic-ext, mul-ext,
exponentiation, base-sum, reducing, reducing-ext, random-access, poseidon-mds) were skimmed for bounds and
canonicality, not verified constraint by constraint against the Rust reference.

### 17. `OuterLogupExt3Verifier.sol` — partial (sumcheck core + PI binding; 1,422 lines, ~500 read)
`_requireFlatShapes` pins every buffer length against the VK: `logRounds = numVars·5·3`,
`gateRounds = numVars·gateDegree·3`, preprocessed `3·(constants+routed)`, witness `3·wires`,
normInverse `6·routed`, `kIs = routed`, `subgroupGenPowers = tau = numVars`,
`publicInputWireMap = 3·PIs`.

`evaluateRound` hand-checked: starting from `a_degree`, folding down with `e = e·x + a_j`, then one final
`e = e·x`, yields `Σ_{j≥1} a_j x^j`; the new claim is `e + (claim − Σa_j)·2⁻¹` with
`2⁻¹ = 0x7FFFFFFF80000001`, i.e. exactly `a_0 + Σ_{j≥1} a_j x^j` for `a_0 = (claim − Σa_j)/2`. The
coefficient sum is reduced once (`mod(s, p)`) before the `2⁻¹` multiply, and at most ten canonical limbs
are summed, so the unreduced bound holds.

PI binding: `eq(row, ·)` is memoised per unique row, starting from the shared-coordinate equality at
scratch `0x100` and multiplying only the coordinates selected by the varying-row-bit mask; `eta^length`
powers are built once and extended. The accumulator applies `eta^length` before adding
`eq(row)·run`, so PI slots are separated by `eta`, matching the documented
`D_PI(x) = Σ_i eta^i·eq(row_i,x)·(W_{c_i}(x) − PI_i)`.

**No finding in the read portion.** Not yet read: `_permutationTerminalFlat` (norm/logUp), `_formalTerms`,
`_eqEvaluation`, `_subgroupEvaluation`, the public `verify*` entry points, and the remaining ~900 lines.

### 18. `spongefish/SpongefishWhirVerify.sol` — partial (index derivation + eval points)
`_challengeIndices`: `mask = numLeaves − 1` (power of two, established by `_validateDomain`), each query
squeezes `ceil(log2(numLeaves)/8)` bytes big-endian and masks. Masking a uniform byte string to a
power-of-two mask stays uniform, so the sampling is unbiased. The squeeze preimage is
`state(32) ‖ "squeeze"(7) ‖ counter_be(8)` = 47 bytes, and the counter is threaded through and written
back, matching the Rust `verifier_message::<u8>` construction. Queries are sorted and deduplicated before
use, matching Rust's `deduplicate=true`; a dedup hit only reduces work, never changes the checked set.

`_computeEvalPoints`: `row = idx / cosetSize`, `col = idx % cosetSize`, exponent `row + col·numCosets`,
point `gen^exponent`, built from a nibble table holding `gen^(m·16^j)` for m=1..15 and advancing
`g ← g^16` per nibble. Group count is `ceil(depth/4)` and the table stride is 15 words, so the exponent
range covers `2^depth = codewordLength`.

**No finding in the read portion.** Not yet read: `_verifyWhirProof`, `_phaseInitial`,
`_receiveCommitmentsAndOod`, `_phaseSumcheck`, `_verifyPow`, `_doIntermediateRound`,
`_openAndVerifyCommitment`, `_openRows`, `_phaseFinalVectorAndMerkle`, `_phaseFinalClaim`,
`_subtractRoundConstraints`, `_accumulateRowDots` (~1,200 lines).

### 19. `_verifyWhirProof` + `_phaseInitial` (245-381)
Phase order matches the documented wire-v3 commit-before-challenge sequence: roots and OOD per commitment,
then the bound evaluation statement, then cross-commitment OOD, then the vector RLC and the constraint RLC,
then the sum, then the initial sumcheck, intermediate rounds, final vector + Merkle, final sumcheck, final
claim. Two hard endings: `ts.transcriptPos == transcript.length` and `ts.hintPos == hints.length`, so no
trailing transcript or hint bytes are ignored. Each commitment root is read from the transcript twice and
must equal both `expectedRoots[c]` and the first read, so a root cannot be swapped between the commitment
and the OOD cycle. `evaluations.length % totalVectors == 0` is enforced before `numLinearForms` is derived.
**Dismissed for the read portion.**

### 20. WHIR rounds, openings, final vector, final claim (521-932)
Sumcheck: `c1 = theSum − 2c0 − c2`, `theSum = (c2·r + c1)·r + c0`, degree-2 fold, with `_verifyPow`
**before** the fold challenge is squeezed, matching Rust's `c0, c2, pow, r` order.
PoW: challenge is squeezed, an 8-byte LE nonce is absorbed from the transcript, the digest's first 8 bytes
are byte-reversed into a LE u64 and compared `<= threshold`; `threshold == max` skips. Bounds-checked
before the read.
Intermediate round order: new root, all OOD points squeezed, all OOD answers absorbed, PoW, open the
previous commitment, sumcheck — matching `irs_commit::receive_commitment`.
`_openAndVerifyCommitment`: round RLC length is `outDomainSamples + rawCount`; OOD answers take the first
`outDomainSamples` coefficients and in-domain row values the rest, so the two groups cannot swap. Eval
points are OOD points then in-domain base-field points with a 3-word stride (c1=c2=0), consistent with a
base-field evaluation.
`_requireFinalOpenings`: Horner `Σ_k finalVector[k]·x^k` per query point, compared modulo p against the
opened values, so the last commitment is tied to the explicit final vector.
`_phaseFinalClaim`: rejects a zero `polyEval` before inverting, derives `linearFormRlc = theSum/polyEval`,
subtracts every stored round constraint, then compares against `Σ rlc[i]·eq(point_i, foldR)`.
**Dismissed for the read portion.** Still unread: `_subtractRoundConstraints`, `_accumulateRowDots`,
`_readEvaluationStatement`, `_completeOodMatrix`, `_accumulateTheSum`, `_foldEval`, and the Merkle helper.

### 21. Norm/logUp terminal — `OuterLogupExt3Verifier.sol:596-894`
Verified the algebra against the documented formula, independently of the code comments:
- adjugate of the multiplication-by-(a+bθ+cθ²) matrix with θ³=2: `s0 = a²−2bc`, `s1 = 2c²−ab`,
  `s2 = b²−ac`; `norm = a·s0 + 2(c·s1 + b·s2) = a³ + 2b³ + 4c³ − 6abc` (expanded by hand).
- recomposition `s0 + θs1 + θ²s2`: `c0 = s0_0 + 2(s1_2 + s2_1)`, `c1 = s0_1 + s1_0 + 2s2_2`,
  `c2 = s0_2 + s1_1 + s2_0` — matches the stores at `0x600/0x620/0x640`.
- `Z = T·N − 1` is implemented as `+ (p−1)` after the product, and `Z_id += rho·Z_sigma` uses the rho
  record; the lambda Horner runs from the last routed wire down, which is `Σ_j λ^j Z_j`.
- `permutationValue = eq(tau,point)·helperZero + kappa·logUpSum`, exactly the documented degree-five
  terminal. `beta`/`gamma` are consumed as base-field scalars (limb 0) applied componentwise to the Ext3
  point, which is what the doc block states; the Rust side is out of scope, so this is a liveness question
  only and the E2E fixtures are the empirical check.
**Dismissed.**

### 22. `_subtractRoundConstraints` + `_accumulateRowDots`
`evalBase`/`evalExt` compute `Π_i (1 + r_i·(x_i − 1))` with `x ← x²` walking the remaining variables
from the top of the folding-randomness vector down to `start`, which is the standard `eq(point, r)` in the
`1 + r(x−1)` form; `d = x − 1` is `addmod(x, p−1, p)`. The base/ext branch is chosen by whether the
point's upper two limbs are zero, matching the 3-word-stride base-field points built earlier.
`_accumulateRowDots` bounds every calldata read (`rowsStart`, `count·rowBytes`, `numCols·limbs·8`),
byte-swaps four 64-bit lanes per word, and rejects any lane `>= p` via `badLanes` before use — so a
non-canonical Arkworks encoding cannot alias a canonical one at the Merkle root. Accumulators are lazily
reduced and stay far below 2^256 (≤ 80 columns × 2^128).
**Dismissed.**

### 23. PI-binding accumulation + evaluation statement + OOD matrix
PI binding walks the public inputs from the last to the first, grouping maximal runs of the same row (≤8).
Within a run `r = r·eta + (W_col − PI_i)`, then `flush` applies `acc = acc·eta^L + eq(row)·r`. Hand-checked
for a 2-element run and two runs: the resulting exponent of `D_i` is the global index `i`, so the value is
`Σ_i eta^i·eq(row_i)·(W_{c_i} − PI_i)`, matching the documented `D_PI`. The column index is range-checked
against `numWires` and reverts with the exact `InvalidMleProof()` selector. `eq` uses `1 − t − x + 2tx`,
the standard form, and the shared-coordinate product is computed once.
`_readEvaluationStatement` requires every masked claim to equal the MLE terminal value and absorbs every
claim (masked or not), so the transcript position is independent of the mask. `_completeOodMatrix` fills a
commitment's own vector slots from its OOD answers and cross-commitment slots from the transcript, matching
the split-commit layout.
**Dismissed.**

### 24. Gate bodies (641-1075) + `SpongefishMerkle` (189/189) + `_formalTerms` + flatten helpers
Gate bodies checked against the documented Plonky2 constraints: constant `c−w`; public-input `w−hash`
with a canonicality guard on each hash limb; arithmetic `w3 − (c0·w0·w1 + c1·w2)`; arithmetic-ext
`D − (c0·(A⊗B) + c1·C)` over the quadratic extension; mul-ext `D − c0·(A⊗B)`; exponentiation with
`v ← v²·(bit·base + (1−bit))` and the claimed-output equality; base-sum `Σ w[i+1]·base^i − w[0]` plus the
per-limb range product; reducing gates chaining `acc ← acc·alpha + c`; random-access booleanity, index
reconstruction and multilinear selection; Poseidon-MDS over six limb planes with the same `mdsPlane` as
the Poseidon gate.

`SpongefishMerkle`: `_packLayer` enforces **strictly ascending** indices (rejecting duplicates and
unsorted lists), which is what stops a prover from forcing true siblings to look like lone nodes and
supplying arbitrary hints. Merge order is `H(sibling‖current)` for odd indices and
`H(current‖sibling)` for even ones; lone nodes read 32 bytes bounded by the descriptor slice; the spare
pair makes the sibling look-ahead read safe; the final state must be exactly one node, index 0, hash ==
root.

`_formalTerms` re-derives `s0 = a²−2bc`, `s1 = 2c²−ab`, `s2 = b²−ac`, `norm = a·s0 + 2(c·s1 + b·s2)`,
matching the inline version used by the terminal. `_flattenRounds`/`_flattenExt3` pin exact shapes and
copy into the flat limb layout.
**Dismissed.**

### 25. Preflight, blob view, eq/subgroup evaluations (final ranges)
`_validateAll` → `_validateProofs` checks every log/gate round coefficient for shape and canonicality;
`_validateTerminalShapeAndCanonical` checks the VK/terminal shapes, every challenge, `kIs`, generator
powers, and every preprocessed/witness/normInverse limb, plus each public input `< p` and each PI-map
entry's row `< 2^numVars` and column `< numRoutedWires`. This is the preflight that makes the
`verifyPrevalidated*` fast paths safe.
`_blobArray` takes a length-prefixed view into the copied blob with an overflow-safe bounds check, and
`verifyPrevalidatedBlob` requires the cursor to land exactly at the end (no trailing bytes).
`_eqEvaluation` is `Π (1 − t − x + 2tx)` with `2p`-based lazy subtraction; `_subgroupEvaluation` is
`Π (1 + x_i·(g_i − 1))` with `g = generator − 1 mod p`, the standard subgroup-vanishing form.
`_mulInPlace`/`_mulAddInPlace` reduce once per output limb.

## Sequential read status
Read line-by-line: `PackedClaimExt3` (405), `CosetInterpolationGateExt3` (371), `PoseidonGateExt3` (544),
`SpongefishMerkle` (189), and essentially all of `Plonky2GateEvaluatorExt3` (1,182),
`OuterLogupExt3Verifier` (1,422), `SpongefishWhirVerify` (1,579) — small helper ranges
(`SpongefishWhirVerify` 1-99, 680-713, 1132-1285, 1405-1460; `Plonky2GateEvaluatorExt3` 1155-1182) were
skimmed rather than read. **No confirmed finding in this area.** Supporting files not read:
`TranscriptV2.sol`, `spongefish/GoldilocksExt3.sol`, `spongefish/WhirLinearAlgebra.sol`,
`spongefish/SpongefishWhir.sol`, `CanonicalWhirProfileV2.sol`, `CircuitConfigV2.sol`.

### 26. `TranscriptV2.sol` (415/415, read in full)
Frame = `"plonky2-mle-v3-frame"(20) ‖ state(32) ‖ tag(1) ‖ len_le(8)` = 61 bytes; the constant's 12
trailing zero bytes are exactly overwritten by the state and tag stores, so the header is contiguous.
Squeeze preimage = `"plonky2-mle-v3-challenge"(24) ‖ state(32) ‖ counter_le(8)` = 64 bytes, with the state
split across the two words and the counter byte-swapped into the low 8 bytes.
**Reduction checked by hand:** `p = 2^64 − 2^32 + 1`, so `2^64 ≡ 2^32 − 1`; the code's radix `0xFFFFFFFF`
is therefore correct. After the per-lane byte reversal the *first* Horner operand is the digest's **most**
significant little-endian limb, so Horner yields `Σ limb_i·(2^64)^i`, i.e. the little-endian integer mod p —
not a reversed sum.
Type separation: every message carries its own tag (`DOMAIN/BYTES/FIELD/FIELD_VEC/EXT3/EXT3_VEC`), and the
coupled round absorbs the round index, the log vector and the gate vector before either challenge is
squeezed, with separate round/challenge domain labels. `squeezeExt3` uses three consecutive counters with
the state unchanged between squeezes, which is correct because squeezing does not absorb.
**Dismissed.** No Fiat–Shamir reuse or type-confusion path found.

### 27. Burn-vs-close assumption — half verified
Contract half (verified): `finalize` sets `latestFinalizedBlockNumber`; `fraudProof` reverts
`SubmissionBeforeFinalizedBlock` when `meta.startBlockNumber <= latestFinalizedBlockNumber`; the truncation
loop reverts on any `sub.finalized`. So a finalized block can never be rolled back, and `lastPostedBlock`
can never drop below a finalized post.
Circuit half (NOT verified by me): the claim that a burn can only be paid after the sender channel's send
block is finalized rests on the receive/import relation requiring the receive cursor to be a finalized
block. That is documented (design spec §2.1/§2.5) but lives in `src/circuits/balance/receive_transfer_circuit.rs`,
which I did not read. **Recorded as reasoned, not proven.**

## Known WHIR/MLE risk classes checked against the pinned verifier (2026-12-08)
1. Disproven capacity-bound conjecture vs Johnson parameters: the pinned whir fork (`leohio/whir@3db5dec`) derives parameters with the JOHNSON bound, not the capacity conjecture — `irs_commit.rs:152-206`: `johnson_slack = unique_decoding ? 0 : √ρ/20`; `list_size = 1/(2·η·√ρ)` (labelled "Johnson list size bound"); `decoding_radius = 1 − √ρ − η`. `WhirPCS::for_constituents` asserts `!WHIR_UNIQUE_DECODING_V2` and uses target 105, PoW 22, inv-rate exp 6, fold 4. The project's own `mle/tasks/head_soundness_review_2026-10-16.md:45,154` documents the aggregate as 101.534561723 bits and states it is a generic-work metric (PoW included), not an unconditional failure probability. The competition's trust assumptions already disclose the <128-bit margins as intentional ⇒ not a reportable gap.
2. Deferred linear-form evaluation (the `final_claim.verify(&forms)` footgun): CLOSED. `spongefish/SpongefishWhirVerify.sol` has an explicit Phase 6 `_phaseFinalClaim` (889-927) that folds the final vector, computes `linearFormRlc = theSum / polyEval`, subtracts EVERY round constraint, and compares against `Σ rlc[i]·eq(point_i, r)` for single-point, dual-point and multi-point (`numLinearForms > 2`) modes, reverting `InvalidMleProof`. It then requires `transcriptPos == transcript.length` and `hintPos == hints.length` (EOF of both streams). `FinalClaimMismatch()` is also declared for the parameter-validation path.
3. Fiat-Shamir binding: the WHIR session/parameters are pinned at deploy (`CanonicalWhirProfileV2.validateCanonical` checks `sessionId == CANONICAL_WHIR_SESSION_ID_V2` and the `keccak256(abi.encode(WhirParams))` digest + protocol id against the 21-row canonical table), and the verifier's absorb order is roots → OOD → evaluation statement → vector RLC → constraint RLC → per-round openings → final vector → final sumcheck → final claim, with the EOF checks above. The plonky2-side `TranscriptV2` binding was verified separately.
