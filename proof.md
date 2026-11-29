# a(p) = 1 for every odd prime p

Written by the lab's guide on 29 Nov 2026 from the argument sketched in the README; the only outside input is Lemma 2 of
Poonen and Rubinstein (SIAM J. Discrete Math. 11 (1998), 135-156; arXiv:math/9508209v3, p. 8). This is a
human-checkable proof, not a machine-checked one.

**Statement.** Let p be an odd prime. Up to translation, rotation and scaling, the regular p-gon is the only convex
equilateral p-gon all of whose interior angles are m*Pi/p with integers 0 < m <= p. Hence A262181(p) = 1.

**Proof.**

1. *Edge vectors.* Take such a polygon with sides of length 1, traversed counterclockwise, and write its edge vectors
   as complex numbers e_1, ..., e_p of modulus 1. At the vertex between e_k and e_(k+1) the interior angle is
   m_k*Pi/p, so the turning angle is Pi - m_k*Pi/p = (p - m_k)*Pi/p: an integer multiple of Pi/p in [0, Pi). Rotate the
   polygon so that e_1 = 1. Then every e_k is a 2p-th root of unity, and since the polygon closes,
   e_1 + e_2 + ... + e_p = 0.

2. *A relation of weight p.* Collecting equal edge vectors gives a relation sum a_i eta_i = 0 with distinct 2p-th
   roots of unity eta_i and positive integers a_i whose sum is p. In the words of Poonen and Rubinstein (their
   formula (4)) this is a relation of weight p. They call a relation minimal when it has no proper nonempty
   subrelation, and note that, by induction on the weight, every relation is a sum of minimal relations.

3. *The lemma.* Lemma 2 of Poonen and Rubinstein: "The only minimal relations (up to rotation) involving only the
   2p-th roots of unity, for p prime, are R_2 and R_p." Here R_2 is 1 + (-1) = 0, of weight 2, and R_p is
   1 + z + z^2 + ... + z^(p-1) = 0 with z = exp(2 Pi i/p), of weight p; "rotation" is multiplication by a root of
   unity, which must itself be a 2p-th root of unity for the relation to stay among 2p-th roots of unity.
   (Their proof, for odd p: every 2p-th root of unity is +z^i or -z^i; if both z^i and -z^i occur, R_2 rotated is a
   subrelation; otherwise the relation reads sum c_i z^i = 0 with integers c_i, and since 1, z, ..., z^(p-1) satisfy
   no rational linear relation other than the multiples of their sum, all c_i are equal, so R_p or its rotation by -1
   is a subrelation.)

4. *Weights.* So p = 2a + p*b, where a rotated copies of R_2 and b rotated copies of R_p make up the relation. As p is
   odd, b >= 1; then b = 1 and a = 0. Hence the edge vectors are, as a multiset, w, w z, w z^2, ..., w z^(p-1) for one
   2p-th root of unity w: p different directions, evenly spaced by 2 Pi/p.

5. *Order.* The polygon is convex and traversed counterclockwise, so its turning angles lie in [0, Pi) and add up
   to 2 Pi: the arguments of e_1, e_2, ..., e_p never decrease and go round the circle exactly once. The p edge
   vectors are distinct, so the arguments increase strictly, and the edges are met in the cyclic order of their
   directions: e_(k+1) = z e_k for every k. Every turning angle is 2 Pi/p, every interior angle is (p - 2) Pi/p: the
   polygon is the regular p-gon.

6. *Existence.* The regular p-gon is convex and equilateral, and its interior angle is m*Pi/p with m = p - 2, where
   0 < p - 2 <= p. So there is exactly one polygon of the kind counted, whether or not mirror images are counted
   separately. QED

**Remarks.**

- The entry's data agree: a(3) = a(5) = a(7) = a(11) = a(13) = a(17) = a(19) = 1.
- The entry already has the formulas a(n) = A292355(n) for n prime or twice prime (Howroyd, 2017), and A292355's own
  formula gives 1 at an odd prime n (only d = 1 contributes: (phi(n) - mu(n)) * binomial(2, 0) / n = 1). The entry
  gives no proof or source for them, and its comment still calls the statement a conjecture. What is new here is
  only the written proof with its source.
- The lemma is about p prime. For composite n there are other minimal relations (Poonen and Rubinstein's Table 1),
  and a(n) > 1.
