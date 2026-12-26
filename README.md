# Erdős #263 — an irrationality regime for perturbations of B^(2^n)

Partial result on the first question of Erdős problem #263 (is a_n = 2^(2^n) an irrationality sequence?). **It is largely a corollary of the classical Erdős–Straus criterion**; what is added is that a bounded *subsequence* suffices, and the application to sequences asymptotic to B^(2^n). It may well be considered known. The general question stays open: the case L_n/A_{n+1} → ∞ is not covered.

## Statement

Let B ≥ 2 be an integer, A_n = B^(2^n), and let b_n be positive integers with b_n/A_n → 1. Let L_n = lcm(b_0, …, b_n). If L_n/A_{n+1} is bounded along some infinite subsequence, then Σ 1/b_n is irrational.

In particular this holds if Π_{j≤n} b_j/A_j is bounded along a subsequence, or if some prime divides b_n for a set of indices n of positive upper density.

Relation to known work: the Erdős–Straus theorem gives the same conclusion when lcm(b_0..b_n)/b_{n+1} is bounded for all n.

## Proof

Let R_n = Σ_{j>n} 1/b_j = (1+o(1))/b_{n+1}; note b_{n+1}/b_n² → 1. Suppose the sum is a/q. Then T_n = q·L_n·R_n is a positive integer. With g_n = gcd(L_{n−1}, b_n),

    T_n/T_{n−1} = (b_n/g_n)·R_n/R_{n−1} = (1+o(1))/g_n ≤ 1 + o(1).

T_n is bounded by some integer H along the subsequence. Choose such an index m so large that all later ratios are below 1 + 1/H. Then T_{m+1} < T_m + T_m/H ≤ T_m + 1, so T_{m+1} ≤ T_m ≤ H; by induction T_n is eventually non-increasing, hence eventually a constant t.

Then the ratio is 1, so g_n = 1 eventually and L_n = b_n·L_{n−1}. From R_{n−1} = 1/b_n + R_n we get t = b_n·t − q·L_{n−1}, i.e. t(b_n − 1) = q·L_{n−1}. Applying this at n + 1 gives b_{n+1} = b_n² − b_n + 1.

Put y_n = b_n − 1/2, so y_{n+1} = y_n² + 1/4, and z_n = log(y_n/A_n) → 0. Then z_{n+1} = 2z_n + e_n with e_n = log(1 + 1/(4y_n²)), so z_n = −Σ_{j≥n} 2^{n−j−1} e_j = O(A_n^{−2}). Hence y_n − A_n = O(1/A_n) → 0, impossible since y_n is a half-integer and A_n an integer.

Special cases: Π_{j≤n} A_j = A_{n+1}/B and L_n ≤ P_n = Π_{j≤n} b_j, so P_n/A_{n+1} = B^{−1} Π b_j/A_j. If p divides m_n of b_0..b_n then L_n ≤ P_n/p^{m_n−1}, and m_n ≥ δn infinitely often gives L_n/A_{n+1} → 0 along those n. ∎

## Novelty

Not found in Koizumi (arXiv:2504.05933, read in part), the erdosproblems.ai entry on #263 or the erdosproblemaday page (no attempts on 26 Dec 2026). Not read: Kovač–Tao, Badea, the end of Koizumi. Likely close to or contained in known results.

## Authorship

backlands420. Idea from ChatGPT (OpenAI) in a cross-review round; proof checked and written up by Claude (Anthropic, via Claude Code). The submitter did not check the mathematics personally. No human referee.
