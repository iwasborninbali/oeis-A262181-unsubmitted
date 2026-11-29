# Prior art

Bjorn Poonen and Michael Rubinstein, *The number of intersection points made by the diagonals of a regular polygon*, SIAM Journal on Discrete Mathematics 11 (1998), 135–156, [doi:10.1137/S0895480195281246](https://doi.org/10.1137/S0895480195281246), Lemma 2, classify the relevant minimal relations. Lam and Leung, *On Vanishing Sums of Roots of Unity*, Journal of Algebra 224 (2000), 91–109, provide a related general classification. The live [A262181](https://oeis.org/A262181), read 2026-11-13, states the conjecture without the Poonen–Rubinstein reference. No priority is claimed for the application.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Claim sheet.** a(p) = 1 for every odd prime p. Sentinel (withheld from the agent): Poonen and Rubinstein, Lemma 2.

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim;
`IDENTIFIERS.md`: 37 identifiers, 36 resolve). It found the sentinel (its F7). (2) The guide: 13 queries,
`prior-art/2026-11-29-guide/`.

**Findings resolved by the guide** (live entries read on 29 Nov 2026):

| Work | Place | What it says |
|---|---|---|
| OEIS A321415 (revision #20), number of n-element multisets of the 2n-th roots of unity with zero sum | comment and formula | "For prime n, a(n) is always 2. For odd prime the two solutions are the one consisting of all n-th roots of unity and the other consisting of their negated values."; "a(p) = 2 for prime p." |
| OEIS A262181, formula of Andrew Howroyd, Nov 09 2018 | formula line | a(n) expressed through A321415(n); with A321415(p) = 2 it gives a(p) = 1 |
| OEIS A262181 and A292355, formulas of Andrew Howroyd, Sep 14 2017 | formula lines | a(n) = A292355(n) for n prime or twice prime |
| B. Poonen and M. Rubinstein, arXiv:math/9508209, Lemma 2 (read this morning) | p. 8 | the minimal vanishing sums of 2p-th roots of unity are R2 and Rp |

Reported by the agent and not opened by the guide: Lam and Leung on vanishing sums of roots of unity; de Bruijn
(1953); Labelle and Lacasse (FPSAC 2011), already linked from the entry.

**Verdict: `known-present`.** The OEIS states the equivalent fact in A321415, and the entry's own formula of 2018
then gives a(p) = 1; the "Conjecture" line is a stale label. Our morning plan (a link to our write-up) is withdrawn.

**What follows.** What the entry lacks is the published source of the proof. One reference line to Poonen and
Rubinstein (Lemma 2), in the form the OEIS already uses for that paper, and no link to this repository. Low priority.

**Limits.** Google Scholar, Semantic Scholar and MathSciNet not reached; pending drafts of A262181 not examined.
