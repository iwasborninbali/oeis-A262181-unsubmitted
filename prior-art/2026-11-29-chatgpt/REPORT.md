> **Unverified report of a ChatGPT agent** (thread `prior-art-a262181`, sent 2026-11-29T09:32:33Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll read the OEIS entry and its references first, then search the equivalent formulations in cyclotomic algebra and vanishing sums of roots of unity. I’ll distinguish explicit prior proofs from results that merely imply the conjecture.

The key result is already in the classical literature on vanishing sums: for $2p$-th roots of unity, a zero sum of exactly $p$ terms must be a rotated regular $p$-cycle. Lam and Leung explicitly trace this to de Bruijn’s 1953 work and to a result of Poonen and Rubinstein. I’m checking those earlier sources and the OEIS cross-references.

The OEIS cross-references provide an additional result: A292355’s published formula, combined with the equality stated in A262181, already implies $a(p)=1$. That implication dates to 2017, although the indexed A262181 text still calls the statement a conjecture. The live entry history and draft endpoints have been inaccessible so far.

# **Independent prior-art search report**

****Athanor Lab — A262181: the conjecture on prime** $n$**

| Field | Result |
| --- | --- |
| Search date | 29 November 2026 |
| Claim investigated | For every odd prime $p$, $a(p)=1$ |
| Verdict | **`known-present`** |
| Confidence in mathematical conclusion | High |
| Confidence in historical completeness | Medium |
| Earliest verified underlying theorem | Gauss, 1801, **Disquisitiones Arithmeticae**, Article 341 |
| Earliest identified structural predecessor | De Bruijn, 1953; attribution verified, original text not accessed |
| Most directly applicable verified publication | Poonen and Rubinstein, 1998, Lemma 2; public preprint from 1995 |
| Existing equivalent OEIS statement | A321415, with additional implicit results in A262181 and A292355 |

****Principal discovery:**** The conjecture follows immediately from a published classification of minimal vanishing sums of roots of unity. Moreover, a cross-referenced OEIS entry explicitly states the equivalent algebraic result. The target entry nevertheless retains its conjecture wording.

## **1. Vocabulary**

The essential change of vocabulary is from the geometry of equilateral polygons to the algebra of nonnegative integer relations among roots of unity.

| Field | Search vocabulary |
| --- | --- |
| Geometry | Convex equilateral polygons, equilateral $n$-gons, regular polygons, rational angles, discrete edge directions |
| Enumerative combinatorics | Closed paths whose steps are roots of unity, closed convex paths, lattice walks, rotationally symmetric polygons |
| Number theory | Vanishing sums of roots of unity, zero sums of roots of unity, minimal vanishing sums, minimal relations |
| Algebra | Cyclotomic polynomials, cyclotomic irreducibility, cyclotomic integers, nonnegative integer relations, cyclic group rings |
| Structural classification | Prime cycles, $p$-cycles, decomposition into minimal sums, weight of a vanishing sum |
| Additive combinatorics | Factorization of cyclic groups, tiling subsets of cyclic groups, spectral subsets |
| Musical mathematics | Perfectly balanced sets, balanced musical sets, cyclically balanced subsets |
| Neighbouring geometry | Reinhardt polygons, extremal equilateral polygons |
| French | Polygones équilatéraux, sommes nulles de racines de l'unité, polynômes cyclotomiques |
| German | Gleichseitige Vielecke, verschwindende Summen von Einheitswurzeln, Primzahl |
| Russian | Равносторонние многоугольники, нулевые суммы корней из единицы, простое число |

### **Mathematical normalization**

The algebraic formulation used for searching and comparing definitions was

$$
\sum_{j=0}^{2p-1}c_j\zeta_{2p}^{\,j}=0,
\qquad
\sum_{j=0}^{2p-1}c_j=p,
\qquad c_j\in\mathbb Z_{\geq0}.
$$

The corresponding polynomial formulation is

$$
P(\zeta_{2p})=0,\qquad P(1)=p,
$$

where $P$ has nonnegative integer coefficients.

This is important because the polygon problem permits repeated edge directions in principle. A result about ****multisets**** of roots is therefore directly applicable, whereas a result restricted to distinct roots requires an additional argument.

## **2. Search log**

### **Reporting conventions**

- ****NR:**** The search interface did not disclose a reliable total number of matching records.
- ****Pooled:**** Results from a batched search could not reliably be assigned individual result counts.
- ****Blocked:**** The requested page or endpoint was inaccessible.
- The inspected-record column identifies the principal records examined; it is not represented as an exhaustive count of all snippets screened.
- Quoted strings in the query column reproduce the principal queries as executed. Closely related searches are grouped by source.

This is a substantive search log, but not a complete machine-generated transcript of every repeated query.

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `https://oeis.org/A262181` | Blocked | Indexed entry; official mirror | F1 |
| 2 | Web / OEIS | `OEIS A262181 convex equilateral polygons conjecture prime` | NR | Target entry | F1 |
| 3 | Web / OEIS | `A262181 equilateral polygons roots unity prime` | NR | Target and related entries | F1–F5 |
| 4 | OEIS official data | `https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A262/A262181.seq` | 1 | 1 | F1 |
| 5 | OEIS b-file | `https://oeis.org/A262181/b262181.txt` | 1 | 1 | F1 |
| 6 | OEIS numeric search | `https://oeis.org/search?q=1,2,1,11,1,42,64,202,1,1557,1,5539,32298,30666,1,405200,1,1035642` | Blocked | 0 | — |
| 7 | OEIS middle terms | `https://oeis.org/search?q=1557,1,5539,32298,30666` | Blocked | 0 | — |
| 8 | OEIS shifted terms | `https://oeis.org/search?q=2,1,11,1,42,64,202` | Blocked | 0 | — |
| 9 | OEIS differences | `https://oeis.org/search?q=1,-1,10,-10,41,22,138` | Blocked | 0 | — |
| 10 | OEIS keyword search | `https://oeis.org/search?q=convex+equilateral+polygon` | Blocked | 0 | — |
| 11 | Indexed OEIS | `site:oeis.org "2, 1, 11, 1, 42, 64, 202"` | NR | Numeric matches | F1 |
| 12 | Indexed OEIS | `site:oeis.org "1, -1, 10, -10, 41, 22, 138"` | NR | Returned snippets | No distinct match |
| 13 | Bare fingerprint | `"1, 2, 1, 11, 1, 42, 64, 202, 1, 1557, 1, 5539, 32298, 30666, 1, 405200, 1, 1035642"` | NR | Matching records | F1 |
| 14 | Bare middle fingerprint | `"1557, 1, 5539, 32298, 30666"` | NR | Matching records | F1 |
| 15 | OEIS cross-references | `site:oeis.org A321415 A103314 A262181` | NR | Cross-referenced entries | F2–F5 |
| 16 | OEIS official data | `https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A321/A321415.seq` | 1 | 1 | F2 |
| 17 | OEIS official data | `https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A292/A292355.seq` | 1 | 1 | F3 |
| 18 | OEIS official data | `https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A103/A103314.seq` | 1 | 1 | F4 |
| 19 | OEIS | `https://oeis.org/A262244` | 1 | 1 | F5 |
| 20 | OEIS | `https://oeis.org/A321414` | 1 | 1 | F6 |
| 21 | OEIS official data | `https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A103/A103306.seq` | 1 | 1 | Related to F4 |
| 22 | OEIS history | `https://oeis.org/history?seq=A262181` | Blocked | 0 | — |
| 23 | OEIS draft | `https://oeis.org/draft/A262181` | Blocked | 0 | — |
| 24 | GitHub OEIS revision history | `https://api.github.com/repos/oeis/oeisdata/commits?path=seq/A321/A321415.seq&per_page=100` | Blocked | 0 | — |
| 25 | GitHub OEIS revision history | `https://api.github.com/repos/oeis/oeisdata/commits?path=seq/A262/A262181.seq&per_page=100` | Blocked | 0 | — |
| 26 | Entry's cited publication | `Labelle Lacasse closed paths whose steps are roots of unity prime convex polygons` | NR | Proceedings paper | F10 |
| 27 | Entry author | `"equilateral" "polygons" "Stuart E Anderson"` | NR | Author and sequence material | F1 |
| 28 | Entry author | `site:squaring.net "convex" "equilateral" polygons prime Anderson` | NR | Author's polygon material | No general proof located |
| 29 | Full-text literature | `Lam Leung vanishing sums roots unity two primes theorem 3.3 de Bruijn Rédei Schoenberg` | NR | Paper and cited predecessors | F8–F9 |
| 30 | Full-text literature | `Poonen Rubinstein number intersection points diagonals regular polygon lemma 2 arxiv` | NR | Preprint; journal record | F7 |
| 31 | Backward citation chase | `de Bruijn "On the factorization of cyclic groups" 1953 pdf` | NR | Bibliographic records; later citations | F9 |
| 32 | Backward citation chase | `"On the factorization of cyclic groups" de Bruijn 370 377 pdf 1953` | NR | Metadata and citations | F9 |
| 33 | Backward citation chase | `Rédei Ein Beitrag zum Problem der Faktorisation von Abelschen Gruppen 1950 pdf` | NR | Historical references | F9 |
| 34 | Backward citation chase | `Schoenberg 1964 linear relations between roots of unity nonnegative coefficients two primes` | NR | Historical references | F8–F9 |
| 35 | Historical literature | `Gauss Disquisitiones Arithmeticae article 341 irreducibility cyclotomic polynomial prime pdf` | NR | Historical and expository works | F11–F12 |
| 36 | Historical literature | `"Several proofs of the irreducibility of the cyclotomic polynomials" pdf` | NR | Author's full-text paper | F12 |
| 37 | French historical literature | `site:fr.wikisource.org Gauss Recherches arithmétiques 341` | NR | Article 341, full text | F11 |
| 38 | zbMATH Open | `site:zbmath.org "vanishing sums" "roots of unity"` | NR | Indexed results | No usable record |
| 39 | zbMATH Open | `site:zbmath.org "Poonen" "Rubinstein" "diagonals"` | NR | Indexed results | No usable record |
| 40 | zbMATH Open | `https://zbmath.org/?q=ti%3A%22On%20vanishing%20sums%20of%20roots%20of%20unity%22` | Blocked | 0 | — |
| 41 | arXiv, all years | `site:arxiv.org ("vanishing sums" OR "equilateral polygons") ("roots of unity" OR "prime")` | NR | Historical and modern papers | F7–F8, F13–F15 |
| 42 | arXiv, last 24 months | Same query, with 730-day recency restriction | NR | Recent papers | F14 |
| 43 | arXiv, recent | `site:arxiv.org "vanishing sums" "roots of unity" after:2024-11-29` | NR | Recent literature | F14 |
| 44 | arXiv, alternative vocabulary | `site:arxiv.org "perfectly balanced" "two prime"` | NR | Musical-set literature | F14 |
| 45 | Semantic Scholar | `site:semanticscholar.org "closed paths whose steps are roots of unity"` | NR | Indexed results | No usable citation list |
| 46 | OpenAlex | `site:openalex.org "on vanishing sums of roots of unity" Lam Leung` | NR | Indexed topic material | No usable citation list |
| 47 | OpenAlex API | `https://api.openalex.org/works/https://doi.org/10.1006/jabr.1999.8089` | Blocked | 0 | — |
| 48 | Crossref API | `https://api.crossref.org/works/10.1006/jabr.1999.8089` | Blocked | 0 | — |
| 49 | A-number citations | `"A262181" -site:oeis.org -iwasborninbali -Kudriashov` | NR | Matching external records | None independent |
| 50 | A-number proof search | `"A262181" "proof" "prime" -iwasborninbali -Kudriashov` | NR | Matching records | None independent |
| 51 | A-number conjecture search | `"A262181" "conjecture" -site:oeis.org -iwasborninbali -Kudriashov` | NR | Matching records | None independent |
| 52 | MathOverflow | `site:mathoverflow.net ("equilateral polygon" OR "vanishing sums") ("prime" OR "roots of unity")` | NR | Related discussions | No exact geometric claim located |
| 53 | Mathematics Stack Exchange | `site:math.stackexchange.com ("equilateral polygon" OR "vanishing sums") ("prime" OR "roots of unity")` | NR | Related geometry discussions | No contradiction or exact prior proof located |
| 54 | SeqFan | `site:list.seqfan.eu "A262181" OR "equilateral polygons"` | NR | Indexed results | None located |
| 55 | SeqFan | `site:list.seqfan.eu "A262181"` | NR | Indexed results | None located |
| 56 | MathWorld | `site:mathworld.wolfram.com "cyclotomic polynomial" OR "equilateral polygon"` | NR | General reference material | No exact claim located |
| 57 | Wikipedia | `site:en.wikipedia.org ("root of unity" OR "cyclotomic polynomial" OR "Reinhardt polygon")` | NR | Related reference material | Alternative vocabulary |
| 58 | Erdős Problems | `site:erdosproblems.com "vanishing sums" OR "equilateral polygons"` | Restricted | Indexed results | None located |
| 59 | GitHub | `site:github.com "A262181" -iwasborninbali -Kudriashov` | NR | Matching repositories | No independent implementation or proof located |
| 60 | GitHub | `site:github.com "vanishing sums of roots of unity"` | NR | Research-code repository | F15 |
| 61 | Zenodo | `site:zenodo.org "A262181" -Kudriashov` | NR | Matching records | None independent |
| 62 | Zenodo | `site:zenodo.org "vanishing sums of roots of unity"` | NR | Indexed research material | None decisive |
| 63 | EuDML | `site:eudml.org "vanishing sums of roots of unity"` | NR | Related indexed material | None decisive |
| 64 | Neighbouring geometry | `Reinhardt polygons prime regular cyclotomic polynomial prime number sides` | NR | Related literature | Distinct problem |
| 65 | Direct geometric phrasing | `"equilateral polygon" "prime" "angles" "multiples" regular` | NR | Geometry results | No exact independent publication located |
| 66 | Multilingual search | `("polygones équilatéraux" OR "sommes nulles de racines de l'unité" OR "gleichseitige Vielecke" OR "verschwindende Summen von Einheitswurzeln" OR "равносторонние многоугольники") prime OR premier OR Primzahl OR простое` | NR | Multilingual results | No earlier geometric statement located |

****Exclusion applied:**** An external search surfaced material apparently mirroring the lab's own work. It was excluded from the prior-art evidence. Neither the verdict nor the mathematical reduction relies on it.

## **3. Findings**

### **F1 — A262181 itself contains an implicit resolution**

Already in the OEIS

****Bibliographic record:**** Stuart E. Anderson, OEIS A262181, **Total number of convex equilateral n-gons with corner angles of m·Pi/n**. Created 14 September 2015. Contributions by Andrew Howroyd, 2017 and 2018.

****Opened sources:**** [Official OEIS data mirror](https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A262/A262181.seq) · [Numerical b-file](https://oeis.org/A262181/b262181.txt)

****Exact location:**** COMMENTS, FORMULA, OFFSET; official data record lines 5, 14–15 and 23–26.

****Quotation:****

> Conjecture: There is only one convex equilateral n-gon for prime n.
>
> a(n) = A292355(n) for n prime or twice prime.

****Search log:**** 1–5, 11–15.

****Status:**** `read in full text`.

****Relationship:**** Same statement as a conjecture; implicit resolution through a formula.

****First public dates:**** Entry dated 14 September 2015; equality with A292355 dated 14 September 2017.

The official data snapshot carries revision number 88, dated 10 August 2025, and retains the conjecture. Nevertheless, its equality with A292355, combined with that sequence's explicit formula, establishes the desired prime values.

A further formula added on 9 November 2018 expresses A262181 in terms of A321415. That formula provides a second independent route to the conclusion.

The numerical data agree with all 18 supplied fingerprint terms. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)raw.githubusercontent.com+1

### **F2 — A321415 explicitly states the equivalent theorem**

Decisive OEIS finding

****Bibliographic record:**** Andrew Howroyd, OEIS A321415, **Number of n element multisets of the 2n-th roots of unity with zero sum**, 8 November 2018.

****Opened source:**** [Official OEIS data mirror for A321415](https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A321/A321415.seq).

****Exact location:**** COMMENTS and FORMULA, lines 7 and 9.

****Quotation:****

> For prime n, a(n) is always 2.

The remainder of that comment identifies the two solutions as all $n$-th roots of unity and their negatives.

****Search log:**** 15–16.

****Status:**** `read in full text`.

****Relationship:**** A stronger algebraic statement, explicitly covering multisets and allowing repeated roots in the initial definition.

****First public date:**** Entry dated 8 November 2018. The precise date on which the individual comment was inserted could not be established without revision history. The current snapshot is dated 10 October 2026.

****Definition comparison:**** Unlike A262181, A321415 distinguishes rotations of the discrete direction set. For odd primes its two solutions describe the same regular polygon after rotation through $\pi/p$.

Consequently,

$$
A321415(p)=2
\quad\Longrightarrow\quad
A262181(p)=1.
$$

This is the most important OEIS finding. The equivalent claim is not merely suggested by numerical terms; it is expressly stated in a directly cross-referenced entry. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)raw.githubusercontent.com

### **F3 — A292355 and its formula already imply the claim**

****Bibliographic record:**** Andrew Howroyd, OEIS A292355, **Number of distinct convex equilateral n-gons having rotational symmetry and with corner angles of m·Pi/n**, 14 September 2017.

****Opened source:**** [Official OEIS data mirror for A292355](https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A292/A292355.seq).

****Exact location:**** COMMENTS and FORMULA, lines 5–9.

****Quotation:****

> a(n) = A262181(n) for n prime or twice prime.

****Search log:**** 15, 17.

****Status:**** `read in full text`.

****Relationship:**** Directly implies the same statement when combined with the published formula.

****First public date:**** Entry dated 14 September 2017. Exact insertion date of its formula was not independently recovered.

The formula is

$$
b(n)=
-\frac{1+(-1)^n}{2}
+\frac1n\sum_{d\mid n}
(\varphi(n/d)-\mu(n/d))
\binom{3d-1}{d-1}.
$$

For an odd prime $p$, the first term vanishes. The divisor $d=p$ contributes zero because

$$
\varphi(1)-\mu(1)=0.
$$

The divisor $d=1$ contributes

$$
\varphi(p)-\mu(p)=p.
$$

Hence

$$
\boxed{b(p)=1.}
$$

The equality in A262181 then yields $a(p)=1$.

The sequences are not identical for general composite arguments. For example, A292355(9) is 10, whereas A262181(9) is 64. This is explained by A292355 counting only polygons with rotational symmetry. It is not a contradiction. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)raw.githubusercontent.com

### **F4 — A103314 contains an earlier subset classification**

****Bibliographic record:**** Wouter Meeussen, OEIS A103314, **Total number of subsets of the n-th roots of 1 that add to zero**, 11 March 2005. Formula contributed by Gareth McCaughan, 12 March 2005.

****Opened source:**** [Official OEIS data mirror for A103314](https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A103/A103314.seq).

****Exact location:**** FORMULA, dated 12 March 2005.

****Quotation:****

> a(2p) = 2^p+2 when p is an odd prime.

****Search log:**** 15, 18, 21.

****Status:**** `read in full text`.

****Relationship:**** Weaker than the required multiset theorem, but establishes its distinct-root counterpart.

****First public date:**** 12 March 2005, according to contribution attribution.

Among the $2p$-th roots there are $p$ opposite pairs. All $2^p$ unions of these pairs sum to zero. There are also the two disjoint regular $p$-cycles. The formula exhausts the possibilities.

Since unions of opposite pairs have even cardinality, the only zero-sum subsets of cardinality $p$ are the two regular $p$-cycles.

This does not, by itself, exclude repeated edge directions in the polygon problem. That stronger result is supplied by F7 and F8.

A103314 also directly references Lam and Leung's paper. Thus a reference to the relevant structural theorem is already present within the OEIS cross-reference network. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)raw.githubusercontent.com

### **F5 — A262244: the nonconvex companion sequence**

****Bibliographic record:**** Stuart E. Anderson, OEIS A262244, companion enumeration of nonconvex equilateral polygons with quantized angles, 15 September 2015.

****Opened source:**** [OEIS A262244](https://oeis.org/A262244).

****Exact location:**** Definition, COMMENTS and initial terms.

****Quotation:**** The defining angular restriction is

> m*Pi/n (0 < m < 2n)

****Search log:**** 15, 19.

****Status:**** `read in full text`.

****Relationship:**** Related only; not a contradiction.

****First public date:**** 15 September 2015.

The convexity requirement is indispensable. Even when the multiset of edge directions is exactly that of a regular polygon, changing the order in which those vectors are traversed need not give a convex polygon.

Accordingly, nonconvex examples at prime values cannot refute A262181's conjecture. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

### **F6 — A321414 provides a generating-function resolution**

****Bibliographic record:**** Andrew Howroyd, OEIS A321414, triangle enumerating zero-sum multisets of roots of unity, 8 November 2018.

****Opened source:**** [OEIS A321414](https://oeis.org/A321414).

****Exact location:**** FORMULA, generating function for an odd-prime root parameter.

****Quotation:**** The relevant generating function, in mathematical notation, is

$$
\frac{2/(1-x^p)-1}{(1-x^2)^p}-1.
$$

****Search log:**** 20.

****Status:**** `read in full text`.

****Relationship:**** Implies the same statement.

****First public date:**** Entry dated 8 November 2018; individual formula revision date unverified.

A321415 is the main diagonal of this triangle. For odd $p$,

$$
\frac{2}{1-x^p}-1
=1+2x^p+2x^{2p}+\cdots.
$$

The other factor contains only even powers. Therefore the coefficient of $x^p$ is exactly 2.

This independently verifies the prime formula appearing in A321415 and supplies another enumeration-based resolution of the conjecture. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

### **F7 — Poonen and Rubinstein: explicit classification for** $2p$**-th roots**

Recommended publication to cite

****Bibliographic record:**** Bjorn Poonen and Michael Rubinstein, “The Number of Intersection Points Made by the Diagonals of a Regular Polygon,” **SIAM Journal on Discrete Mathematics**, ****11****(1), 135–156, February 1998.

****Opened identifiers:****

[arXiv:math/9508209v1 — original public preprint](https://arxiv.org/pdf/math/9508209v1)

[DOI: 10.1137/S0895480195281246](https://epubs.siam.org/doi/10.1137/S0895480195281246)

****Exact location:**** Lemma 2, in the section on relations among roots of unity; page 9 of the original preprint.

****Quotation:****

> The only minimal relations (up to rotation) involving only the 2p-th roots of unity, for p prime, are R2 and Rp.

****Search log:**** 29–30, 41; also found through the backward citations in F8.

****Status:**** `read in full text` — preprint version. Journal bibliographic record verified separately.

****Relationship:**** A stronger statement that directly establishes the polygon claim.

****First verified public date:**** 2 August 1995, arXiv version 1. The manuscript is dated 30 January 1995.

Here $R_2$ is the relation corresponding to an opposite pair of roots, while $R_p$ corresponds to the complete set of $p$-th roots.

The lemma classifies all minimal relations in the relevant root system, not merely those arising from convex polygons.

Every vanishing multiset can be decomposed into minimal vanishing submultisets. Thus a vanishing multiset of weight $p$ consists of some number $r$ of opposite pairs and some number $s$ of regular $p$-cycles:

$$
p=2r+ps,\qquad r,s\geq0.
$$

Since $p$ is odd, the only possibility is

$$
r=0,\qquad s=1.
$$

The multiset of edge directions is consequently a single regular $p$-cycle.

This is a precise, independently published prior result, predating A262181 by approximately two decades. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+2

### **F8 — Lam and Leung: the general two-prime theorem**

****Bibliographic record:**** Tsit Yuen Lam and Ka Hin Leung, “On Vanishing Sums of Roots of Unity,” **Journal of Algebra**, ****224****(1), 91–109, 2000.

****Opened identifier:**** [arXiv:math/9511209](https://arxiv.org/pdf/math/9511209).

****Exact location:**** Theorem 3.3(2), page 7 of the preprint; Corollary 3.4 and accompanying remarks, page 8.

****Relevant statement:**** In the authors' group-ring notation, the nonnegative kernel of the evaluation map, when the root order has two distinct prime divisors, is generated by the sums over the two corresponding prime-order subgroups.

****Quotation from the historical remarks:****

> This result can be traced back to the work of de Bruijn [DeB: §3].

****Search log:**** 29, 31–34, 41.

****Status:**** `read in full text`.

****Relationship:**** A substantially stronger structural theorem.

****First public date:**** 13 November 1995, arXiv version 1.

In modern terminology, every vanishing sum of roots whose order has at most two distinct prime divisors decomposes into rotated prime cycles with nonnegative multiplicities.

For order $2p$, the weight argument in F7 applies without modification.

The authors explicitly identify Poonen and Rubinstein's Lemma 2 as the corresponding special case. They also trace their more general decomposition result to de Bruijn.

****Important distinction:**** The paper's celebrated main theorem on the possible **weights** of vanishing sums is not sufficient by itself to establish uniqueness. It is the nonnegative decomposition theorem in Section 3 that supplies the necessary structural information. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+2

### **F9 — De Bruijn and the earlier historical lineage**

****Bibliographic record:**** Nicolaas Govert de Bruijn, “On the Factorization of Cyclic Groups,” **Indagationes Mathematicae**, ****15****, 370–377, 1953.

****Opened source:**** [Eindhoven University of Technology publication record](https://research.tue.nl/en/publications/on-the-factorization-of-cyclic-groups/).

****Exact location:**** Section 3, according to Lam and Leung's explicit attribution.

****Quotation from the original:**** Not supplied, because the original text was not accessible.

****Search log:**** 29, 31–34.

****Status:**** `known from a citation`.

****Relationship:**** An earlier source of the stronger decomposition theorem, according to F8.

****First public date:**** 1953; precise publication day not established.

The backward citation search also identified earlier work by Rédei and later work by Schoenberg on integer relations between roots of unity. Lam and Leung discuss these predecessors in connection with their group-ring kernel theorem.

There is a distinction between generation of all integer relations, where negative coefficients are permitted, and generation of nonnegative relations. The former does not automatically establish the latter.

Lam and Leung additionally note an incompleteness in a proof in Rédei's 1950 work and refer to subsequent treatments.

For this reason, I do not attribute the exact nonnegative classification to Rédei in 1950 without examining the original statements.

****Historical conclusion:**** De Bruijn's 1953 paper is the earliest specifically identified predecessor of the modern structural classification in this search. It is not the earliest full-text-verified source. ![](https://www.google.com/s2/favicons?domain=https://research.tue.nl&sz=32)research.tue.nl+2

### **F10 — The publication already cited in A262181**

****Bibliographic record:**** Gilbert Labelle and Annie Lacasse, “Closed Paths Whose Steps Are Roots of Unity,” **Discrete Mathematics & Theoretical Computer Science Proceedings**, AO, FPSAC 2011, Reykjavik, 599–610.

****Opened identifiers:****

[DOI: 10.46298/dmtcs.2937 — publication record](https://dmtcs.episciences.org/en/articles/2937)

[Full proceedings paper](https://combinatorics.cis.strath.ac.uk/fpsac2011/proceedings/dmAO0153.pdf)

****Exact location:**** Lemma 2.1, page 600; subsequent prime-order enumeration in Section 3.

****Relevant formula:****

$$
P(\zeta_n)=0
\quad\Longleftrightarrow\quad
\Phi_n(X)\mid P(X).
$$

****Search log:**** 26; also F1's LINKS section.

****Status:**** `read in full text`.

****Relationship:**** General framework from which the result follows using prime cyclotomic irreducibility.

****First public date:**** Proceedings dated 2011. The publication platform records 31 December 2010; the precise first-publication chronology was not resolved.

The paper establishes a correspondence between closed walks in a finite set of root-of-unity directions and admissible polynomials divisible by a cyclotomic polynomial.

It is directly relevant to A262181, but its results for walks whose steps are $p$-th roots should not be confused with the polygon problem, whose initial direction set has order $2p$.

I did not identify in this paper a statement explicitly phrased as the prime uniqueness conjecture of A262181. Nevertheless, the paper already supplies the general polynomial framework required for its elementary proof. ![](https://www.google.com/s2/favicons?domain=https://dmtcs.episciences.org&sz=32)dmtcs.episciences.org+1

### **F11 — Gauss, 1801: the earliest verified underlying theorem**

Historical foundation

****Bibliographic record:**** Carl Friedrich Gauss, **Disquisitiones Arithmeticae**, 1801, Section VII, Articles 339–341.

Full text consulted in the French translation by A.-C.-M. Poullet-Delisle, **Recherches arithmétiques**, Courcier, 1807.

****Opened source:**** [Section VII of the French translation](https://fr.wikisource.org/wiki/Gauss_-_Recherches_arithm%C3%A9tiques/Section_septi%C3%A8me).

****Exact location:**** Article 339 defines the polynomial; Article 341 states and proves its irreducibility over the rational numbers.

****Quotation from Article 341:****

> les coefficiens A, B, … L ne peuvent pas être tous entiers ni rationnels.

****Search log:**** 35–37.

****Status:**** `read in full text` — historical French translation, not the original Latin edition.

****Relationship:**** A foundational theorem from which the claim follows by a short elementary argument.

****First public date:**** 1801.

For prime $p$, the polynomial

$$
\Phi_p(X)=1+X+\cdots+X^{p-1}
$$

is irreducible over $\mathbb Q$.

This implies that every rational linear relation among all $p$-th roots of unity has constant coefficients, which in turn gives the required uniqueness result for sums of $p$ many $2p$-th roots.

The theorem and proof in Article 341 were inspected, rather than relying solely on modern historical attributions. ![](https://www.google.com/s2/favicons?domain=https://fr.wikisource.org&sz=32)Wikisource

### **F12 — Modern confirmation of the historical attribution**

****Bibliographic record:**** Steven H. Weintraub, “Several Proofs of the Irreducibility of the Cyclotomic Polynomials,” **The American Mathematical Monthly**, ****120****(6), 537–545, 2013.

****Opened source:**** [Author's full-text PDF](https://www.lehigh.edu/~shw2/c-poly/several_proofs.pdf).

****Exact location:**** Introductory historical discussion.

****Quotation:****

> The irreducibility of Φp(x) for p prime was first proved by Gauss [4, article 341]

****Search log:**** 35–36.

****Status:**** `read in full text`.

****Relationship:**** Corroborates the historical priority of the underlying theorem.

****First public date:**** Published in 2013; earlier manuscript circulation not investigated.

This corroborates F11 independently of the direct historical text. It does not claim that Gauss formulated the equilateral-polygon enumeration problem itself. ![](https://www.google.com/s2/favicons?domain=https://www.lehigh.edu&sz=32)Lehigh University+1

### **F13 — Modern additive-combinatorial formulation**

****Bibliographic record:**** Izabella Łaba and Itay Londner, “On the Structure of Spectral and Tiling Subsets of Cyclic Groups,” **Forum of Mathematics, Sigma**, ****10****, e23, 2022.

****Stable publication record:**** ![](https://www.google.com/s2/favicons?domain=https://www.cambridge.org&sz=32)Cambridge Core

****Exact location:**** Theorem 5.2.

****Quotation:****

> can be expressed as a disjoint union (i.e., as multisets, counting multiplicities) of p- and q-cycles.

****Search log:**** 29, 41; forward literature search from the Lam–Leung theorem.

****Status:**** `read in full text`.

****Relationship:**** Restatement of the stronger two-prime decomposition theorem.

****First public date:**** Publication in 2022; earliest preprint date not established in this search.

This finding confirms that the same structural result is established in the modern literature on cyclic tilings and spectral sets.

It is not a competing discovery of the A262181 conjecture. Rather, it illustrates the extent to which its algebraic content is already standard in neighbouring fields.

### **F14 — Recent work in musical mathematics**

****Bibliographic record:**** Paul Lascabettes, Sidney Ali, Alexandre Popoff and Moreno Andreatta, “Construction, Enumeration and Duality of Perfectly Balanced Musical Sets of Order $2pq$,” 2026.

****Opened identifier:**** [arXiv:2611.05441](https://arxiv.org/abs/2611.05441).

****Exact location:**** Section 1, discussion following Definition 1.4.

****Relevant statement:**** The authors recall the classification for orders with two distinct prime factors before developing the three-prime case.

****Quotation:**** The alternative terminology is

> Perfectly Balanced Musical Sets

****Search log:**** 41–44.

****Status:**** `read in full text`.

****Relationship:**** Related only as a new research contribution; explicitly relies on the older structural results.

****First public date:**** 3 November 2026.

In musical mathematics, a collection of pitches represented by equally spaced points on a circle is perfectly balanced when its vector sum vanishes.

This is closely related to the root-of-unity formulation of the polygon problem.

The new paper investigates order $2pq$, beyond the two-prime order $2p$ needed for A262181. It demonstrates active research in the surrounding subject within the requested 24-month window. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

### **F15 — Computational classification and research repositories**

****Bibliographic record:**** Louis Christie, Kenneth J. Dykema and Igor Klep, “Classifying Minimal Vanishing Sums of Roots of Unity,” preprint, 2020.

****Opened identifiers:****

[arXiv:2008.11268](https://arxiv.org/abs/2008.11268)

[Associated research-code repository](https://github.com/lchristie/Sums-of-Roots-of-Unity)

****Exact location:**** Introduction and classification results; associated computational repository.

****Quotation:****

> Classifying Minimal Vanishing Sums of Roots of Unity

****Search log:**** 41, 60.

****Status:**** `read in full text`.

****Relationship:**** Related only.

****First public date:**** August 2020.

This work develops computational classifications of minimal vanishing sums, including higher weights and more complicated orders.

The repository establishes that computational work on the broader problem exists independently of Athanor. It does not establish that its authors are currently investigating the particular OEIS conjecture. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

## **4. Mathematical verification of applicability**

The decisive issue in a prior-art search of this kind is whether the published algebraic theorem really implies the geometric claim under exactly the stated definitions.

It does.

### **4.1. From polygons to vanishing sums**

Let $P$ be a convex equilateral $p$-gon satisfying the angular restriction, where $p$ is an odd prime.

Normalize its side length to 1. Orient its boundary counterclockwise, and rotate it so that one edge has direction 1 in the complex plane.

Every exterior turning angle is an integer multiple of $\pi/p$, because the interior angles have that property. Therefore every edge vector belongs to

$$
\mu_{2p}=\{z\in\mathbb C:z^{2p}=1\}.
$$

Since the polygon closes, its edge vectors satisfy

$$
e_1+\cdots+e_p=0.
$$

This is precisely a vanishing sum of weight $p$ in the $2p$-th roots of unity.

### **4.2. Application of Poonen and Rubinstein**

By F7, every minimal component of this relation is either an opposite pair or a rotated regular $p$-cycle.

The equation $p=2r+ps$ forces the sum to consist of exactly one $p$-cycle.

The edge directions are therefore equally spaced by $2\pi/p$.

Convexity forces those directions to occur in circular order around the polygon.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20187%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%20transform%3D%22translate(84%2C85)%22%3E%3Ccircle%20r%3D%2258%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.17%22%20stroke-dasharray%3D%223%204%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%223.429011037612589e-15%22%20y2%3D%22-56%22%20stroke%3D%22%2316836c%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%22none%22%2F%3E%3Ccircle%20cx%3D%223.5514757175273244e-15%22%20cy%3D%22-58%22%20r%3D%224%22%20fill%3D%22%2316836c%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%2232.915974128378494%22%20y2%3D%22-45.30495168499706%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Ccircle%20cx%3D%2234.09154463296344%22%20cy%3D%22-46.92298567374695%22%20r%3D%223%22%20fill%3D%22%239ca3af%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%2253.2591649125286%22%20y2%3D%22-17.304951684997054%22%20stroke%3D%22%2316836c%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%22none%22%2F%3E%3Ccircle%20cx%3D%2255.161277945118904%22%20cy%3D%22-17.92298567374695%22%20r%3D%224%22%20fill%3D%22%2316836c%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%2253.2591649125286%22%20y2%3D%2217.304951684997054%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Ccircle%20cx%3D%2255.161277945118904%22%20cy%3D%2217.92298567374695%22%20r%3D%223%22%20fill%3D%22%239ca3af%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%2232.915974128378494%22%20y2%3D%2245.30495168499706%22%20stroke%3D%22%2316836c%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%22none%22%2F%3E%3Ccircle%20cx%3D%2234.09154463296344%22%20cy%3D%2246.92298567374695%22%20r%3D%224%22%20fill%3D%22%2316836c%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%223.429011037612589e-15%22%20y2%3D%2256%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Ccircle%20cx%3D%223.5514757175273244e-15%22%20cy%3D%2258%22%20r%3D%223%22%20fill%3D%22%239ca3af%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%22-32.91597412837849%22%20y2%3D%2245.30495168499706%22%20stroke%3D%22%2316836c%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%22none%22%2F%3E%3Ccircle%20cx%3D%22-34.09154463296343%22%20cy%3D%2246.92298567374695%22%20r%3D%224%22%20fill%3D%22%2316836c%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%22-53.2591649125286%22%20y2%3D%2217.30495168499706%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Ccircle%20cx%3D%22-55.161277945118904%22%20cy%3D%2217.922985673746954%22%20r%3D%223%22%20fill%3D%22%239ca3af%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%22-53.259164912528604%22%20y2%3D%22-17.304951684997047%22%20stroke%3D%22%2316836c%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%22none%22%2F%3E%3Ccircle%20cx%3D%22-55.16127794511891%22%20cy%3D%22-17.922985673746943%22%20r%3D%224%22%20fill%3D%22%2316836c%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%22-32.9159741283785%22%20y2%3D%22-45.30495168499705%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Ccircle%20cx%3D%22-34.09154463296345%22%20cy%3D%22-46.92298567374694%22%20r%3D%223%22%20fill%3D%22%239ca3af%22%2F%3E%3Ccircle%20r%3D%222.5%22%20fill%3D%22currentColor%22%2F%3E%3C%2Fg%3E%3Cg%20transform%3D%22translate(256%2C85)%22%3E%3Cpolygon%20points%3D%223.5514757175273244e-15%2C-58%2055.161277945118904%2C-17.92298567374695%2034.09154463296344%2C46.92298567374695%20-34.09154463296343%2C46.92298567374695%20-55.16127794511891%2C-17.922985673746943%22%20fill%3D%22%2316836c%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%2316836c%22%20stroke-width%3D%222.5%22%20stroke-linejoin%3D%22round%22%2F%3E%3Ccircle%20cx%3D%223.5514757175273244e-15%22%20cy%3D%22-58%22%20r%3D%223%22%20fill%3D%22%2316836c%22%2F%3E%3Ccircle%20cx%3D%2255.161277945118904%22%20cy%3D%22-17.92298567374695%22%20r%3D%223%22%20fill%3D%22%2316836c%22%2F%3E%3Ccircle%20cx%3D%2234.09154463296344%22%20cy%3D%2246.92298567374695%22%20r%3D%223%22%20fill%3D%22%2316836c%22%2F%3E%3Ccircle%20cx%3D%22-34.09154463296343%22%20cy%3D%2246.92298567374695%22%20r%3D%223%22%20fill%3D%22%2316836c%22%2F%3E%3Ccircle%20cx%3D%22-55.16127794511891%22%20cy%3D%22-17.922985673746943%22%20r%3D%223%22%20fill%3D%22%2316836c%22%2F%3E%3C%2Fg%3E%3Cpath%20d%3D%22M153%2085%20H185%20M178%2078%20L185%2085%20L178%2092%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%20stroke-linecap%3D%22round%22%20stroke-linejoin%3D%22round%22%2F%3E%3Cg%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%3Ctext%20x%3D%2284%22%20y%3D%22160%22%20font-weight%3D%22600%22%3ESelect%20one%20p-cycle%3C%2Ftext%3E%3Ctext%20x%3D%2284%22%20y%3D%22175%22%20opacity%3D%22.7%22%3EFrom%202p%20directions%3C%2Ftext%3E%3Ctext%20x%3D%22256%22%20y%3D%22160%22%20font-weight%3D%22600%22%3ERegular%20p-gon%3C%2Ftext%3E%3Ctext%20x%3D%22256%22%20y%3D%22175%22%20opacity%3D%22.7%22%3EConvex%20edge%20ordering%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)Illustration for p = 5. The algebraic theorem eliminates every possible multiset of five edge directions except the two rotated regular cycles.

All sides are equal and all exterior angles are $2\pi/p$. Thus the polygon is regular.

$$
\boxed{A262181(p)=1.}
$$

Straight interior angles permitted by A262181 cause no exception: the resulting edge directions are distinct, so straight corners are eliminated by the theorem itself.

### **4.3. Elementary proof directly from Gauss's theorem**

There is also a self-contained reduction that does not require the modern classification.

Let

$$
\zeta=e^{2\pi i/p}.
$$

Because $p$ is odd, the $2p$-th roots of unity are precisely

$$
\{\zeta^j,-\zeta^j:0\leq j<p\}.
$$

Let $u_j$ and $v_j$ be the multiplicities of $\zeta^j$ and $-\zeta^j$ among the edges.

Closure gives

$$
\sum_{j=0}^{p-1}(u_j-v_j)\zeta^j=0.
$$

By the irreducibility of $\Phi_p(X)$, all the coefficients must be equal:

$$
u_j-v_j=c
$$

for some integer $c$.

If $c=0$, then the total number of edges is even:

$$
p=\sum_j(u_j+v_j)=2\sum_j u_j,
$$

a contradiction.

Otherwise,

$$
p=\sum_j(u_j+v_j)
\geq \sum_j|u_j-v_j|
=p|c|.
$$

Consequently, $c=\pm1$, and equality holds throughout.

If $c=1$, every $u_j=1$ and every $v_j=0$. If $c=-1$, the reverse holds.

These are exactly the two multisets described in A321415.

Convexity once again completes the geometric argument. $\square$

****Attribution distinction:**** This reduction is supplied here to verify the applicability of the historical theorem. I am not claiming that Gauss printed this polygon proof in 1801.

## **5. Disagreements and definition checks**

The following discrepancies were encountered during the search.

| Issue | Observation | Effect on claim |
| --- | --- | --- |
| Rotations | A321415 distinguishes discrete rotations; A262181 identifies them | Explains 2 versus 1 |
| Repeated directions | A103314 counts subsets; A321415 counts multisets | F7–F8 supply the necessary stronger result |
| Convexity | A262244 admits nonconvex polygons | Not a counterexample |
| Straight angles | A262181 permits interior angles equal to $\pi$ | Prime theorem remains valid |
| Rotational symmetry | A292355 counts only the rotationally symmetric subset | Composite values can differ |
| A262181 correction | Entry records a correction to $a(10)$ in 2017 | Unrelated to odd primes |
| A321415 example | Example gives $a(4)=12$, but its own arithmetic and sequence data give 10 | Apparent typographical error |
| A321415 flat paths | Two comments give inconsistent counts of flat paths for even $n$ | Irrelevant for odd primes |
| A103314 composite formula | An older conjectural prime-power expression contains $+2$, inconsistent with the established distinct-prime formula containing $-2$ | Unrelated to the valid $2p$ specialization |
| Reinhardt polygons | These involve additional extremal-geometric constraints | Not an equivalent definition |

The apparent exclusion of a 180-degree angle in A292355 concerns an exterior reversal producing a flattened walk, rather than an ordinary straight interior angle in a simple convex polygon.

No discrepancy affecting the prime claim was found. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)GitHub+3

## **6. Answers to Q1–Q5**

### **Q1. Is the statement, or a stronger one, already established?**

Yes — High confidence

The exact required structural theorem appears in Poonen and Rubinstein's Lemma 2, publicly available from ****2 August 1995**** and published in 1998.

Lam and Leung's more general theorem, publicly available from November 1995 and published in 2000, also establishes the claim.

The latter authors trace the two-prime decomposition theorem to de Bruijn in 1953. I verified this historical attribution but could not read the original 1953 statement.

The earliest verified mathematical foundation is Gauss's 1801 theorem on the irreducibility of prime cyclotomic polynomials, from which the result follows by the elementary argument in Section 4.3.

****Findings:**** F7–F12.

### **Q2. Is it already in the OEIS?**

Yes — High confidence

There are three separate reasons:

- ****A321415 explicitly states the equivalent prime theorem****, identifying precisely the two possible multisets of edge directions.
- A262181's formula dated September 2017, together with the formula in A292355, already implies the desired prime values.
- The 2018 formulas connecting A262181, A321414 and A321415 give a further derivation.

The conjecture wording nevertheless remains in the available official A262181 data snapshot.

I did not find an independent, explicitly labelled geometric proof in A262181 itself. Pending drafts and complete revision history could not be inspected.

****Findings:**** F1–F6.

### **Q3. Is the claim contradicted anywhere?**

No — High confidence

No counterexample or conflicting prime value was located.

More decisively, the full-text-verified theorem and the elementary proof eliminate the possibility of a counterexample under the stated definitions.

Several unrelated discrepancies in composite values, examples and degeneracy conventions were found and are recorded in Section 5.

****Findings:**** F1–F8, F11.

### **Q4. Is the object known under another name or in another field?**

Yes — High confidence

Its equivalent or encompassing formulations include:

- Vanishing sums of roots of unity of prescribed weight.
- Nonnegative elements of a cyclotomic evaluation kernel.
- Closed convex paths with discrete root-of-unity steps.
- Decomposition into prime cycles.
- Zero-sum multisets of roots of unity.
- Balanced circular configurations in musical mathematics.

The most exact equivalence is the classification of weight-$p$ vanishing multisets of $2p$-th roots, modulo rotation.

Reapplying Q1–Q3 in that vocabulary produces positive prior-art findings, an explicit equivalent OEIS result and no contradiction.

****Findings:**** F2, F4, F7–F8, F10, F13–F15.

### **Q5. Is someone working on it now?**

Adjacent research confirmed — Medium confidence

Yes, for the broader problem of classification and enumeration of vanishing sums of roots of unity.

The November 2026 paper on perfectly balanced musical sets of order $2pq$ is especially relevant. It uses the two-prime classification as established background and investigates a more complicated root order.

I did not locate independent current work specifically attempting to prove A262181's prime conjecture. This negative finding is less secure than the positive mathematical findings because citation-index access, repositories and unpublished drafts were not exhaustively searchable.

****Findings:**** F14–F15.

## **7. Verdict**

Prior-art classification

# **known-present**

High confidence in classification

The mathematical claim is established by published literature and already represented in the OEIS, both explicitly in an equivalent formulation and implicitly in the target entry's formulas.

The appropriate verdict is **`known-present`**, rather than merely `follows`, because A321415 expressly contains the equivalent classification of the two zero-sum multisets for prime $p$. Furthermore, A262181's own formula linking it to A292355 already implies uniqueness. Poonen and Rubinstein's 1995 preprint supplies an explicit earlier classification, with de Bruijn's 1953 work identified as a structural predecessor. Gauss's 1801 irreducibility theorem supplies an even earlier mathematical foundation. The persistence of the word “Conjecture” in A262181 is therefore a documentation issue, not evidence that the underlying result is mathematically open.

### **Recommendation for the intended OEIS submission**

Since the lab intends to submit only a link line, the most directly relevant independently published reference is Poonen and Rubinstein, Lemma 2.

****Suggested OEIS link line****

Bjorn Poonen and Michael Rubinstein, [The number of intersection points made by the diagonals of a regular polygon](https://arxiv.org/abs/math/9508209), SIAM J. Discrete Math. 11 (1998), 135–156. See Lemma 2.

This would add useful documentation to the entry without asserting mathematical priority for a result already established in the literature.

A separately written elementary geometric proof could still be useful as an exposition or clarification, provided the established prior art is acknowledged.

## **8. Not covered**

The following limitations prevent this report from being described as a fully exhaustive literature search under every provision of `LITERATURE-SEARCH.md`.

| Required coverage | Limitation |
| --- | --- |
| OEIS live revision history | History endpoints were inaccessible. The date of insertion of individual undated comments could not be verified. |
| Pending OEIS drafts | Draft access failed. No conclusion concerning pending submissions is possible. |
| Native OEIS sequence matching | Full, middle, shifted and difference searches were attempted but blocked. Indexed searches are not a complete substitute. |
| zbMATH Open | Direct and indexed searches did not yield usable full bibliographic records. |
| Citation indices | OpenAlex, Crossref and Semantic Scholar did not provide a usable comprehensive citation graph during the session. |
| Google Scholar | No complete native Google Scholar result set was examined. General full-text web indexing and arXiv were used instead. |
| Exhaustive forward citation chasing | Several relevant citing works were found, but citation chasing was not continued to demonstrable saturation. |
| De Bruijn, 1953 | Original full text not accessed. Attribution relies on Lam and Leung's explicit historical discussion. |
| Rédei and Schoenberg | Original historical papers were not verified in sufficient full-text detail to establish exact priority. |
| Original Gauss Latin edition | Article 341 was read in the 1807 French translation rather than the 1801 Latin printing. |
| Journal typeset versions | The accessible author preprints were used for the principal modern theorem statements. |
| Author's supplementary material | Not every Anderson illustration, numerical attachment and program linked by A262181 was individually inspected. |
| Recursive OEIS cross-references | All four explicit direct cross-referenced entries were inspected. Their entire recursive cross-reference networks were not exhausted. |
| Recent talks and contests | No exhaustive specialist conference, seminar or contest archive search was completed. |
| AI-agent result collections | Public web, GitHub and Zenodo searches were attempted, but no comprehensive registry of these collections was available. |
| Non-English literature | Limited French, German and Russian searching was undertaken. Other languages were not systematically searched. |
| Search result counts | The interface did not expose dependable per-query totals or complete screening counts. |
| Complete query transcript | Principal exact queries are logged; some repeated variants and navigation operations are not individually enumerated. |

No correspondence, registration, login, posting, or OEIS editing was undertaken.

These limitations materially affect the ability to identify the earliest explicit geometric formulation, determine the exact chronology of OEIS comments, and rule out concurrent unpublished work. ****They do not undermine the positive prior-art conclusion****, which rests on independently verified full-text theorem statements, official OEIS data, and an explicit mathematical reduction.

****Final assessment for Athanor:**** The conjecture should be treated as a known mathematical consequence requiring improved OEIS documentation. The defensible contribution is the identification and explanation of its connection to established cyclotomic and vanishing-sum theorems, not a claim of first proof of the underlying result.
