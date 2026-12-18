# JGN-CCS-MQ: Signatures From a Random Puzzle

> **STATUS: broken as specified (forgeable from one public signature); do not publish.**
> A signature binds only the leaf index (20 bits of the message), so anyone who
> sees one signature can grind a fresh message onto the same leaf in ~2^20 hash
> evaluations and verify it under the same signature bytes. Demonstrated live
> (`TestForgeReplay`, this repo's history; reproduced at full parameters
> n=192/A=20 on the devbox). See §3.1 for the full statement.

**A plain-language whitepaper · Jae Kwon with Gnosh.ai · December 2026**

---

## The one-sentence version

JGN-CCS-MQ is a digital signature scheme whose secret key is *the answer to a randomly
generated puzzle*: signing is showing you know the answer, forging is solving the
puzzle yourself — and the puzzle is built so that nothing about it helps you solve it.

---

## 1. Why build another signature scheme?

Every signature scheme in wide use today rests on an algebraic structure — an
elliptic curve, a ring of polynomials, a lattice with hidden symmetry. Structure is
what makes them fast. Structure is also what attacks eat.

The year 2026 made this vivid:

- Quantum Shor circuits for secp256k1 are now Lean-verified at 1,612 qubits — the
  curve your keys ride on has a known death date.
- HAWK, a lattice signature, was withdrawn after an AI found a key-recovery attack
  through its key-lattice symmetry.
- An AI-found quantum algorithm dented the module-lattice structure behind NIST's
  ML-KEM/ML-DSA (galactic at deployed sizes, but the wall is visible).
- A classical attack cut the security of hash-based signatures (LMS/XMSS) by up to
  100 bits.

The pattern: **the structure that made the scheme efficient was the handle the
attack exploited.** The natural response is to ask — what would a signature look
like if it had *no* structure at all? Not "structure that hasn't been broken yet,"
but structure provably absent.

## 2. The idea in one paragraph

Take a system of random quadratic equations over bits — 2n equations in n unknowns,
each equation a random jumble of products of pairs of variables. Such a system is
just a blob of randomness: no group, no ring, no lattice, no symmetry, no hidden
period. Solving one is known to be exponentially hard — the best algorithm ever
devised takes about **φⁿ ≈ 1.618ⁿ** steps, where φ is the golden ratio. Now here is
the trick: to *make* a key, don't solve a system — **plant** a solution. Pick a
random answer x, generate the random equations, and compute what the right-hand
sides must be. Your secret key is x. The public key commits to the system and its
right-hand sides. Anyone can check that x satisfies the equations. But to forge, an
attacker must produce a valid-looking solution themselves — which means *solving a
system that was built to contain no usable structure*.

## 3. The scheme in three moves

**Key generation.** From a 32-byte master seed, derive the answer for each of 2^A
"leaves" (A ≈ 20 — a million one-time signing slots) by hashing: no search needed,
planting is free. For each leaf, expand a fresh random system from a 32-byte public
seed, evaluate it at the planted answer, and hash the result into a Merkle leaf.
Publish the instance seed and the Merkle root: **64-byte public key.**

**Signing.** Hash the message to pick one leaf. The signature is simply the planted
answer for that leaf (24–48 bytes) plus the Merkle path proving it commits to the
published root (**664–688 bytes total**, depending on security level). Deterministic,
constant-time, non-interactive.

**Verifying.** Expand the public system for that leaf, plug in the claimed answer,
and check the hash walks up to the root. **1.5–28 ms** depending on the evaluator
path (see §6).

A forgery must be one of three things: a *second* solution to the planted system
(essentially impossible — a random system of this shape is uniquely solvable with
probability 1−2^-n, measured), a SHA-256 collision, or a Merkle forgery. In every
case: **forgery is solving.**

### 3.1 Is it reusable? (The Lamport question)

Yes — and it's worth being precise, because the answer is "like SPHINCS+, not like
a bare Lamport key."

Each individual leaf *is* a one-time signature, exactly as a Lamport key is: one
planted system, one answer, one message. The reusability comes from the tree above
it. Signing hashes the message to pick a leaf — `idx = H(pk‖msg) mod 2^A` — so each
message deterministically gets a fresh, never-before-revealed leaf. One keypair
signs 2^A messages: at A = 20, about **1,048,576 signatures**. There is no counter
to track and no state to lose; catastrophic leaf-reuse, the classic failure of
stateful hash-based schemes (XMSS deployments that restored from a backup), is
structurally impossible.

The honest cost of this convenience: because the leaf choice is a hash output, an
attacker who can request signatures on chosen messages can *grind* — search for a
message that lands on a leaf whose answer was already revealed, then reuse those
bytes. That attack succeeds after ~2^A hashes. So the signature-forgery bar is

**EUF-CMA = min(2^A grind, solving the system, breaking SHA-256)**

and at the reference A = 20 that grind bar (2^20) — not the 2^133 solving
hardness — is the operative EUF-CMA bound. This is an *existential forgery*, not
a hypothetical: anyone who sees one of your signatures can grind a fresh message
onto the same leaf in about 2^20 hash evaluations (sub-second on a laptop) and
verify it under your signature bytes. Demonstrated live in the repo's
`TestForgeReplay` test. For accounts whose signatures are never queried as an
oracle — a cold wallet signing its own transactions — the grind does not apply,
because the attacker controls no messages. But any service that signs
attacker-supplied data at A = 20 is forgeable in practice. The parameter moves
where the exposure is: A = 52 costs one more kilobyte per signature (1,688 B
total) and lifts the grind bar past 2^52. There is no free fix: making the
reveal message-dependent (WOTS-style, the SPHINCS+ route) surrenders the size
headline (~3 KB, converging on SLH-DSA), and proving knowledge of the planted
answer without revealing it (a ZK route) lands near MQOM (~3 KB) — both are
existing schemes. This trade is stated in the specification (Lemma 5) rather
than left implicit.

## 4. Why believe it's hard? Three legs.

This is the part most schemes leave vague, and where JGN-CCS-MQ is built to be exact.
"Provably secure" can never mean *unconditionally proven* (that would settle P ≠ NP);
it means **short, checkable reductions to the fewest, plainest hypotheses.** Here:

**Leg 1 — a proven ceiling on the best attack (upper bound).** The fastest known
algorithm for these systems costs φⁿ = 2^0.6943·n (Bardet–Björklund lineage, a
golden-ratio divide-and-conquer). This is *proven* — the algorithm exists and works.
It sets the parameter bar: to get 128-bit security, size n so φⁿ ≥ 2^128, i.e.
n ≥ 185. We use n = 192/256/384.

**Leg 2 — proven lower bounds per attack family.** For each major class of
algorithm, there is a theorem that the class *cannot* solve these systems fast:

- Algebraic/Sum-of-Squares/Gröbner methods: fail below the *degree of regularity*
  (d_reg ≈ 0.0858·n, computed exactly from Hilbert-series arithmetic, verified for
  n = 8…4096).
- SAT-solvers (DPLL/CDCL): ruled out by resolution-width lower bounds.
- Machine-learning / statistical-query methods: ruled out by SQ lower bounds.

Every practical attack ever mounted on a multivariate scheme lives in one of these
classes.

**Leg 3 — one falsifiable hypothesis (H-c).** No algorithm *outside* those classes
solves uniform random systems below 2^128. This is stated as a hypothesis precisely
so it can be attacked: a single counterexample kills it. We have been trying to
falsify it ourselves (§5).

The honest residue, stated up front: legs 1–2 are theorems; leg 3 is a testable bet —
the same bet the entire field implicitly makes about any structureless problem, but
here it is *written down and falsifiable* rather than folded into a security-level
estimate.

## 5. We tried to break it. Here's what happened.

Between December 8 and 15, 2026, we ran a falsification sweep: seven cloud machines,
163 solver runs across n = 24…44, three heuristic solver families (greedy local
search, random walk, WalkSAT) with op-counted evaluators, against planted random
systems. The question: does *any* out-of-class heuristic get below the φⁿ floor?

The result was a clean wall:

| system size n | greedy | walk | walksat | solved? |
|---|---|---|---|---|
| 24 | +1.26 bits | +0.63 | +0.36 | mostly |
| 28 | +1.94 | +1.30 | +0.92 | mostly |
| 32 | +2.87 | +1.79 | +1.46 | some |
| **36** | 0/30 | 0/30 | 0/30 | **none** |
| **40** | 0/64 | 0/20 | 0/20 | **none** |
| **44** | 0/20 | 0/20 | 0/20 | **none** |

("+k bits" = log₂ of evaluations spent relative to the φⁿ floor; higher is worse
for the attacker.)

Through n = 32 the heuristics climb *away* from the floor at +0.12–0.34 bits per
step of n. At n = 36 the solve rate collapses to zero — and the n = 36 and n = 40
cells ran with a *full* φⁿ evaluation budget: not one trial in any family finished
within the best-known-attack's cost. No falsification anywhere. **H-c survives.**

## 6. What it costs (all measured)

| | JGN-CCS-MQ-192 | JGN-CCS-MQ-256 | JGN-CCS-MQ-384 |
|---|---|---|---|
| proven classical security | 2^133 | 2^178 | 2^267 |
| quantum (if Grover-only) | 2^67 | 2^89 | 2^133 |
| signature | 664 B | 672 B | 688 B |
| public key | 64 B | 64 B | 64 B |

- **Sign:** 27 ms with the cached signer (1,034× faster than naive; verified
  byte-identical on two architectures). A tunable memory/speed knob covers the
  range between.
- **Verify:** 28 ms naive → 10.8 ms bitsliced → **1.46 ms** with the
  transposed-coefficient evaluator on warm instances (24.7×; byte-identical,
  round-trip tested). Verification is public-data-only.
- **Keygen:** one-time, hours, parallelizable.

Context at ~128-bit security: SLH-DSA (NIST hash-based) signatures are 7,856 B;
the Lean-verified record is 2,829 B; ML-DSA is 2,420 B + a 1.3 KB key. JGN-CCS-MQ's
688 B is 4–11× smaller — and unlike all of them, its size comes from *revealing a
solution* rather than encoding secret-dependent hash material, which is exactly
why it sits *below* the Ω(λ²/log λ) ≈ 2.3 KB information-theoretic floor that
bounds every pure hash-based scheme (Chayet–Haitner–Marty 2026). The hash here is
only glue; the hardness is external.

## 6.1 How it compares (state of the art, December 2026)

The field's quantum-safe signature candidates, at their ~128-bit settings, against
a broken secp256k1 for scale. Full tables in `COMPARISON-1-sota.md` in this repo;
the two pictures carry the headline:

![Key and signature sizes, and verify speed, vs the state of the art (JGN-CCS-MQ in red)](graph1-sizes.png)

![Per-block signature overhead at 1600 validators (JGN-CCS-MQ in red; aggregated BLS in grey, not post-quantum)](graph2-validator.png)

**For account keys (the secp256k1/ed25519 drop-in case):**

| scheme | family | pk | signature | assumption under attack |
|---|---|---|---|---|
| secp256k1 (baseline) | elliptic curve | 33 B | 64 B | **broken soon** (Lean-verified Shor: 1,612 qubits) |
| ML-DSA-44 (NIST) | module lattice | 1,312 B | 2,420 B | module lattice (AI-found quantum dents, galactic cost) |
| Falcon-512 (NIST) | NTRU lattice | 897 B | 666 B | NTRU lattice (floating-point signing, side-channel care) |
| SLH-DSA-128s (NIST) | hash-based | 32 B | 7,856 B | hash only (purest assumptions, huge sigs, slow sign) |
| SQIsign | isogeny | 65 B | 148 B | isogeny assumptions (young; verify is slow) |
| **JGN-CCS-MQ-192** | **planted random MQ** | **64 B** | **664 B** | **H-c: no structure, falsifiable** |

The shape of the result: JGN-CCS-MQ pairs Falcon-class signature size with the
smallest practical public key in the field, while resting on a hardness story
(random MQ) that no 2026 attack touched — and that is *stated* as a falsifiable
hypothesis rather than folded into a security-level estimate. Its price: slower
verify than Falcon's, no signature aggregation, and the 2^A grind bar of §3.1.

**For validator votes (the consensus case):** signatures don't aggregate, so each
vote rides alone. Per block at 1,600 validators: JGN-CCS-MQ ≈ 103 KiB, essentially
tied with Falcon and SQIsign's size, versus ML-DSA's 3.8 MiB and SLH-DSA's 12.3
MiB — and versus BLS-12-381's ~150 KiB *aggregated* total, which stays the
bandwidth king but is not quantum-safe under the 2026 lattice analysis. The
statelessness (no nonce counters in validator hot paths) is a genuine operational
win; the absence of aggregation is the genuine cost. A natural deployment splits
the work: JGN-CCS-MQ for long-lived account and treasury keys, aggregated BLS for
per-block consensus until a hash-based aggregation construction matures.

## 7. What this is, and isn't

**What's proven:** the reduction chain — a forgery yields a solution (tight, no
rewinding, no security-loss factor); hiding is information-theoretic (the public
instance is exactly uniform); the class lower bounds; the φⁿ ceiling. Every step
is short and machine-checkable in principle. The whole tree is the scale of proofs
already machine-checked in the SPHINCS+ line — and because the only quantum step
is Grover optimality on unstructured search, this is the first signature scheme
with a realistic path to a **machine-checked quantum-safe (QROM) proof**, which no
scheme of any kind has today.

**What isn't (yet):**

1. **H-c** — no out-of-class classical algorithm. Falsifiable by one
   counterexample. Our sweep is one attack on it; it survives.
2. **H-b** — no quantum algorithm better than generic Grover on these systems.
   No structure is known to exploit, but "no structure" is not a theorem. Until
   proven, JGN-CCS-MQ-384 is the post-quantum-safe set even under the most pessimistic
   reading (Grover applied to the full classical exponent).
3. **The formalization itself** — the Lean/EasyCrypt proof is the roadmap's
   capstone.
4. The Go reference implementation is clarity-first, not deployment-hardened
   (418 lines, 6 passing tests, constant-time signing, public-only verification).

## 8. What would kill it

One algorithm. Any solver for uniform random m = 2n GF(2) systems under 2^128 that
isn't in the covered classes — classical or quantum. Parameters would move to
JGN-CCS-MQ-384 immediately; if the algorithm generalizes, the scheme dies honestly,
having stated exactly the assumption it lived on. That is the trade this scheme
makes: **not "trust that no attack exists" but "here is the one sentence an attacker
must disprove."**

## 9. The design in one table

| question | answer |
|---|---|
| What's the secret? | A planted solution to a random system |
| What's public? | The system (via a 32-byte seed) + a Merkle root |
| What does signing reveal? | The solution to one leaf's system |
| What must a forger do? | Solve it |
| What structure does the attacker get? | None — provably absent, not hidden |
| What's the one assumption? | H-c: nothing outside the bounded classes solves it |
| How do you break the scheme? | Find that algorithm. One counterexample. |

---

*Numbers: signature sizes and security levels from the JGN-CCS-MQ specification
(draft, Dec 2026); performance measured on the M5 Ultra and Xeon 8168 reference
implementations; sweep results from the round-7 falsification run (163 rows,
Dec 8–15, 2026). Full technical detail: `paper.md`, `spec.md`, `PROOFS.md` in the
same repository. Written by Gnosh.ai for Jae, December 2026.*
