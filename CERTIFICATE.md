# Verification certificate

## Claim

Poonen and Rubinstein's Lemma 2 implies that each admissible prime-sided polygon in A262181 is regular.

## Evidence

| What | Path | Author and date | Coverage | Result |
|---|---|---|---|---|
| Producer | Lab answer, provenance in README | ChatGPT, 2026-11-12; reviewed by Claude Code | Identification of known lemma | Matches |
| Independent source check | [Paper, Lemma 2](https://klein.mit.edu/~poonen/papers/ngon.pdf) | OpenAI Codex, 2026-11-13 | Minimal roots-of-unity relations and geometric correspondence | Matches |

Both checks use the same published lemma; no code or input data is shared.

## Replayed for this repository

2026-11-13, macOS local workstation: read the paper's Lemma 2 and checked the odd-weight decomposition and edge-vector correspondence against the entry.

## Not covered

The paper's proof and sequence terms were not independently reverified; no new classification theorem is claimed.

## Guide's independent check

29 November 2026, the lab's guide (Claude), on the lab's server. Source read: arXiv:math/9508209v3 (PDF of 23 pages,
SHA-256 d0c6a9e3...).

- The definitions after formula (4) (relation, weight, minimal relation, "any relation can be represented as a sum
  of minimal relations") and Lemma 2 on p. 8 of that version: "The only minimal relations (up to rotation) involving
  only the 2p-th roots of unity, for p prime, are R_2 and R_p." The guide checked the lemma's short proof for odd p
  (as written it uses that every 2p-th root of unity is +z^i or -z^i, which needs p odd; the entry's offset is 3, so
  p = 2 is not needed).
- The guide wrote the complete argument as `proof.md` (edge vectors are 2p-th roots of unity; a relation of weight p;
  p = 2a + pb forces one rotated R_p; convex order gives the regular p-gon; existence) and checked every step.
- The entry's data agree at p = 3, 5, 7, 11, 13, 17, 19. The live entry A262181 (revision #88 of 10 Aug 2025) still
  has the unattributed line "Conjecture: There is only one convex equilateral n-gon for prime n." and no reference to
  Poonen and Rubinstein. Its formula lines (Howroyd, 2017 and 2018) with A292355's formula already give the value 1
  at odd primes, without proof or source in the entry.
- This is a human-checkable proof, not a machine-checked one.


## Verdict

complete — source read and claim matched.
