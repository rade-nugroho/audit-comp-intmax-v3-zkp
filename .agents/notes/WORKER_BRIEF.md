# Worker brief — Immunefi "Audit Comp | Intmax V3"

You are one of several auditors working in parallel on this repository. Each of you owns one in-scope
area. This file is the shared context; your own prompt names your area.

## What we are doing and why

The user is competing in the Immunefi audit competition for INTMAX v3 (7–20 Dec 2026, USD 21,000 pool).
Rewards go only to **valid, in-scope findings with a runnable PoC**. A finding without a passing PoC earns
nothing, and a finding that restates a public known issue is invalid. So the job is to find real bugs,
prove each one with a PoC that runs here, and write it up. A plausible-sounding bug that you could not
prove is still worth recording, but it must be labelled as unproven.

## Read these first

- `/tmp/imm/scope.txt`, `/tmp/imm/resources.txt`, `/tmp/imm/information.txt` — the competition pages
  as saved text (navigation boilerplate at top and bottom; the content is in the middle). These are the
  authority on scope, impacts, known issues and PoC rules.
- `.agents/notes/DEEPLEARN.md` — a prior study index: architecture, invariants with file:line, a ranked
  hunt list. Treat its hunt list as hypotheses, and re-check any line number before relying on it.
- `.agents/skills/intmax-v3-solidity-audit/` — `SKILL.md` plus `references/` (contract reference,
  design spec summary, competition rules, PoC standards).
- `doc/design_spec.md` — the protocol spec. `doc/audit/` and
  `contracts/lib/polygon-plonky2/mle/{README.md,audit,tasks}` — INTMAX's own internal reviews.

## Pinned code

- This repo at `8a126b9584c7ec010b18515eb5615dba8fa643f4`.
- `contracts/lib/polygon-plonky2` (intmax-plonky2) at `47cd45fddb4e9d25989b28e4241029f4f9d22f32`.

## Impacts that pay (there is no Low)

- **Critical**: protocol insolvency; a soundness bug in a ZK circuit, the Plonky3 AIRs or the on-chain
  MLE/WHIR verifier (a proof of a false statement accepted on L1 or by co-signers); direct theft of user
  funds; permanent freezing of funds.
- **High**: revealing a holder's encrypted balance, a transfer amount or a Regev secret key to anyone but
  its owner, beyond what close claims disclose by design; temporary freezing of funds for ≥ 24 hours.
  A verifier that rejects valid proofs is paid through the freezing impacts.
- **Medium**: contract unable to operate for lack of token funds; griefing.

## What does not pay

- Public known issues KI-01..KI-14 and the "Intended behaviour" list in `/tmp/imm/scope.txt`. Read both
  lists in full before you spend time on a hypothesis.
- Issues disclosed in the repos before the competition, and limitations stated in code comments.
- A root cause already in INTMAX's internal reviews, **unless the fix is incomplete or introduces a new
  bug**. Incomplete fixes are a good place to look.
- Anything needing a privileged role (deployer, block-producer admin) to misbehave, all co-signers of a
  channel colluding, producer censorship, attacks on the primitives themselves, or work beyond the
  design points (WHIR ≈101.5 bits, recursion Poseidon ≈95 bits, Regev STARK ≈100 bits).
- Out-of-scope code: see the "Out of scope" section of `/tmp/imm/scope.txt`.

The page also lists "Code with limited testing or review (in scope)" — the late-incoming adapter,
`claimLateDeposit`, verifier areas the re-audit skipped, and the verifier's 7 Nov gas rewrite and 26 Nov
proof-of-work change, which postdate every review. Those are the least-examined places.

## PoC rules

1. The PoC runs in the repo's own Foundry or Rust test suites, at the pinned commits. Circuits are built
   with `--features authenticated-tail-receive`, in release mode. **In-scope code stays unmodified.**
   Adding new test files is fine.
2. For a circuit or AIR soundness bug, the PoC may change witness generation, trace generation or prover
   tooling to build the false proof. Constraint code, AIR code, verifier code and verifier data must not
   change, and the false proof must verify against the circuit as built.
3. For the on-chain verifier, the PoC is a Foundry test showing `PinnedMleVerifierV2`, built with one of
   the production configs in `contracts/test/data/*_mle_config.json`, accepting crafted proof bytes.
4. Immunefi's generic rules also apply: no pseudocode, no partial PoC, print each step and the funds at
   risk, give exact commands.

## Machine and tooling — please respect these, several workers share the machine

- macOS arm64, **16 GB RAM**, 10 cores. The competition says circuit PoCs need 20–40 GB, so heavy
  circuit tests may not fit here. Do the reading and reasoning first. Before running a heavy Rust test,
  check that no other heavy `cargo`/`rustc` job is running (`pgrep -lf 'cargo|rustc'`) and run one test
  at a time. If a PoC cannot run for lack of memory, say exactly that in your notes — do not claim it
  passes.
- Rust: `rust-toolchain.toml` pins `nightly-2025-03-23`; rustup was installing it when you started, so
  the first `cargo` call may wait. All workers share `target/`; cargo's build lock serialises builds.
  Tests: `cargo test --release --features authenticated-tail-receive <filter>`.
- Foundry: the competition pins **1.5.1**. The user's active version is 1.8.4 at `~/.foundry/bin`, and
  it should stay active — do not run `foundryup`. A side-by-side 1.5.1 was being downloaded to
  `~/.foundry/versions/foundry-rs/v1.5.1/` when you started.
- **Run every forge command through `bash .agents/bin/forge-pinned <args>`** (from `contracts/`:
  `bash ../.agents/bin/forge-pinned test ...`). The wrapper uses 1.5.1 when it is present and falls
  back to 1.8.4 with a warning, and it holds a machine-wide lock so that only one forge build runs at a
  time: the workers share `contracts/out` and `contracts/cache`, and a via-IR build of these contracts
  is heavy. Expect to wait for the lock. If the wrapper printed the fallback warning, say in your notes
  that the result still needs confirming on 1.5.1.
- Foundry config: solc 0.8.29, `via_ir = true`, `evm_version = "prague"`. Use `--match-path` or
  `--match-contract` so a run does not execute the whole suite.

## Hard limits

- Never test against the Sepolia deployment, any public testnet or mainnet. Local test suites and local
  chains only. This is a competition rule and breaking it disqualifies the user.
- Do not `git commit`, `git push`, open issues or PRs, or send findings anywhere off this machine. The
  git `origin` is a public fork, and publishing an unpatched bug is a prohibited activity.
- Do not submit anything to Immunefi. The user submits.
- Do not edit in-scope source files, and do not edit other workers' notes.

## What to write

- Coverage log: `.agents/notes/coverage/<your-area>.md`. For every function, circuit or component you
  review, one entry: what you checked, and for every hypothesis either **confirmed** (PoC path, exact
  command, pasted passing output) or **dismissed** (file:line evidence and the reason). Update it as you
  go, so the work survives if you are interrupted.
- One report draft per confirmed finding: `.agents/notes/findings/<your-area>-NN-<slug>.md`, in this
  shape: title; severity and the exact impact line from the scope page; commit; root cause with
  file:line; attack steps; PoC path and exact command; pasted PoC output; funds at risk; why Immunefi's
  feasibility limits do not downgrade it; why it is not KI-01..KI-14 or intended behaviour.
- PoCs: Foundry in `contracts/test/poc/` (or `mle/contracts/test/poc/` in the submodule), Rust in
  `tests/poc_<name>.rs`.

## What to report back

Lead with what you found. For each candidate say plainly which of these it is: confirmed with a PoC you
ran and saw pass; believed real but PoC not finished or not runnable here (and why); dismissed. Then
list which parts of your area you reviewed fully, which only partly, and which not at all. An honest
"reviewed X, found nothing" is useful; an unverified claim of a Critical costs the user their
credibility with the triagers.
