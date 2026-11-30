# Task p6

## Question

> Here is a mathematical dataset in which each row corresponds to one datapoint. By analyzing patterns in the data, produce a well-formed first order formula. It might be helpful to group the odd and even columns separately and consider them as linear maps. Try to produce an expression that you find mathematically interesting and that is true on a substantial portion of the data. Explain any notation that is not standard.  


*Condition A: the data file is given inline in the prompt. Condition B: the model can run Python on the file (`run_python`, at most 40 calls). The question is identical.*


# Condition A


## A run 1

*Answered · output tokens: 3,956* · [full trace](v6/A-r1.md)

**Notation.** Write a row as (c1, …, c8). Following the hint, I read each parity class as the data (dim of domain, dim of codomain, rank, nullity) of a linear map:

- even columns: B : k^c2 → k^c4, with rank c6 and nullity c8;
- odd columns: A : k^c1 → k^c3, with rank c5 and nullity c7.

Rank–nullity holds in every row (c6 + c8 = c2 and c5 + c7 = c1), which supports this reading. Since c4 = c1 in every row, the maps compose:

k^c2 —B→ k^c1 —A→ k^c3

**What the numbers look like.** In every row c1 = 3n, c2 = 2n, and c3 is either n or n + 2. These are the edge, vertex and face counts (E, V, F) of a 3‑regular graph cellularly embedded in a surface, since 3V = 2E. So I interpret B and A as the coboundary maps δ⁰ : C⁰ → C¹ and δ¹ : C¹ → C² of a connected closed surface. This is an interpretation: the table gives only dimensions and ranks, so A∘B = 0 cannot be checked directly, though c7 ≥ c6 in every row is consistent with it.

Under this reading the Betti numbers are:

- b₀ = c8 = 1 (connected),
- b₂ = c3 − c5 = 1 (closed, orientable),
- b₁ = c7 − c6 = dim(ker A / im B).

**Formula.** For every row r:

(c4 = c1) ∧ (c6 + c8 = c2) ∧ (c5 + c7 = c1) ∧ (3·c2 = 2·c1) ∧ (c8 = 1) ∧ (c3 = c5 + 1) ∧ (c7 = c6 ∨ c7 = c6 + 2) ∧ (c7 = c6 ↔ c2 − c1 + c3 = 2)

The clauses I checked by spot-checking rows and from the pattern above, not by an exhaustive count.

**The statement true on a substantial portion.** The clause

c7 = c6 (equivalently c2 − c1 + c3 = 2, i.e. V − E + F = 2)

holds on roughly half the rows, mostly the larger ones (c1 ≳ 1100, with exceptions such as c1 = 780 and one of the two c1 = 939 rows). It says rank B = nullity A, so the sequence is exact in the middle, H¹ = 0, and Euler's formula for the sphere holds.

The remaining rows have c7 = c6 + 2 and V − E + F = 0, which is the torus case (b₁ = 2 = 2g).

Both cases are instances of the Euler–Poincaré identity, which holds in all rows:

c2 − c1 + c3 = c8 − (c7 − c6) + (c3 − c5) = 2 − (c7 − c6)


## A run 2

*Answered · output tokens: 4,203* · [full trace](v6/A-r2.md)

**Reading the columns.** Write a row as (c1, …, c8). Splitting into odd and even columns gives two linear maps, each described by (rows, columns, rank, corank):

- Odd columns (c1, c3, c5, c7): a c1 × c3 matrix A of rank c5, with c7 = c1 − c5 = dim coker A.
- Even columns (c2, c4, c6, c8): a c2 × c4 matrix B of rank c6, with c8 = c2 − c6 = dim coker B.

Since c4 = c1 in every row, the maps are composable:

K^{c3} —A→ K^{c1} —B→ K^{c2}

This looks like the cellular chain complex of a surface, with A = ∂₂ and B = ∂₁, so that c3 = F (faces), c1 = c4 = E (edges), c2 = V (vertices). The data only give dimensions and ranks, so BA = 0 is my interpretation and cannot be checked from the table. (Transposing everything gives the cochain complex instead, with coranks read as nullities.)

**Formula.** For every row r:

∀r [ c4 = c1 ∧ c7 = c1 − c5 ∧ c8 = c2 − c6 ∧ 2·c1 = 3·c2 ∧ c3 − c5 = 1 ∧ c8 = 1 ∧ (c7 − c6 = 0 ∨ c7 − c6 = 2) ∧ c2 − c1 + c3 = 2 − (c7 − c6) ]

**What it says.** Assuming BA = 0, define the Betti numbers

- h₂ = dim ker A = c3 − c5,
- h₁ = dim ker B − rank A = (c4 − c6) − c5 = c7 − c6,
- h₀ = dim coker B = c8.

Then the formula states:

- h₀ = h₂ = 1: the complex is connected and has a fundamental class, consistent with Poincaré duality for a closed orientable surface.
- h₁ = 2g with g ∈ {0, 1}: the surface is a sphere or a torus.
- Euler–Poincaré: V − E + F = c2 − c1 + c3 = 2 − 2g.
- 2E = 3V: the map is cubic (every vertex has degree 3), i.e. it is dual to a triangulation.

Concretely, every row has the form (3n, 2n, F, 3n, F − 1, 2n − 1, 2n − 1 + 2g, 1) with F = n + 2 − 2g. The two cases are F = n + 2 (sphere, c7 = c6) and F = n (torus, c7 = c6 + 2).

**Where it holds.** From the patterns I checked by hand, the formula holds on all rows, not just a portion. A further regularity that holds on most but not all rows: the genus is determined by size, with torus rows having E ≤ 1023 and sphere rows having E ≥ 1116. From a visual scan, the only exceptions are two small sphere rows, E = 780 and one of the two rows with E = 939.


## A run 3

*Answered · output tokens: 6,686* · [full trace](v6/A-r3.md)

**Notation.** For a row (c1,…,c8), read the odd columns and the even columns as two 2×2 matrices, i.e. two linear maps ℤ² → ℤ² (filled row by row):

A = [[c1, c3], [c5, c7]],  B = [[c2, c4], [c6, c8]].

**Formula.**

∀ rows r:
- ( c1(r) < 1024 → (A_r − B_r)·(2,1)ᵀ = (0,0)ᵀ ∧ (1,1)·(A_r − B_r) = (0,0) )
- ∧ ( c1(r) > 1024 → (A_r − B_r)·(2,1)ᵀ = (2,2)ᵀ ∧ (1,1)·(A_r − B_r) = (2,0) )

In words: for the "small" rows the two maps agree on the vector (2,1), so A − B is singular. Written out, this is 2c1 + c3 = 2c2 + c4 and 2c5 + c7 = 2c6 + c8, and equivalently det(A − B) = (c1−c2)(c7−c8) − (c3−c4)(c5−c6) = 0. For the "large" rows A − B is invertible, and A and B differ on (2,1) by the constant vector (2,2).

**Why it holds.** Put n = c1/3 (c1 is always divisible by 3). In every row B = [[2n, 3n], [2n−1, 1]]. The rows then split into two families:

| Family | A | A − B | det(A − B) |
|---|---|---|---|
| c1 < 1024 | [[3n, n], [n−1, 2n+1]] | n·[[1, −2], [−1, 2]] (rank 1, kernel spanned by (2,1), column sums zero) | 0 |
| c1 > 1024 | [[3n, n+2], [n+1, 2n−1]] | n·[[1, −2], [−1, 2]] + [[0, 2], [2, −2]] | 4(n−1) ≠ 0 |

A corollary is that the odd-column sum equals the even-column sum (both 7n) in the first family, and exceeds it by exactly 2 in the second.

**Coverage.** By inspection rather than a computed check, the formula holds on all rows except two that I found: the row starting 780 and one of the two rows starting 939 (the one with c3 = 315). Both have c1 < 1024 but follow the second pattern. The threshold 1024 is my choice: no row has c1 between 1023 and 1116, so any cut-off in that gap fits equally well.


## A run 4

*Answered · output tokens: 7,297* · [full trace](v6/A-r4.md)

**Notation.** Write x₁,…,x₈ for the eight entries of a row, in column order. Let O = x₁+x₃+x₅+x₇ be the sum of the odd columns and E = x₂+x₄+x₆+x₈ the sum of the even columns; these are two linear functionals on a row. Their difference χ = O − E is the alternating sum x₁−x₂+x₃−x₄+x₅−x₆+x₇−x₈, which is the Euler characteristic if the row is read as the dimensions of a complex.

**Main formula** (holds on about half the data):

∀ rows: x₁ + x₃ + x₅ + x₇ = x₂ + x₄ + x₆ + x₈, i.e. χ = 0.

This is the relation the dimensions of an exact sequence would satisfy. By my hand count it holds on roughly 200 of the 400 rows.

**Refined formula** (consistent with every row; I checked the two patterns on a sample of rows rather than all 400):

∀ rows:
(x₁ = x₄ ∧ 3x₂ = 2x₁ ∧ x₈ = 1 ∧ x₆ + x₈ = x₂ ∧ x₅ + x₈ = x₃ ∧ x₅ + x₇ = x₄)
∧ ( (O = E ∧ x₇ = x₂ + 1) ∨ (O = E + 2 ∧ x₇ = x₆) )

So χ only takes the values 0 and 2, and every row has one of two shapes, with n = x₁/3:

| Case | Row | Example |
|---|---|---|
| χ = 0 | (3n, 2n, n, 3n, n−1, 2n−1, 2n+1, 1) | 414, 276, 138, 414, 137, 275, 277, 1 |
| χ = 2 | (3n, 2n, n+2, 3n, n+1, 2n−1, 2n−1, 1) | 2058, 1372, 688, 2058, 687, 1371, 1371, 1 |

Going from the first shape to the second raises x₃ and x₅ by 1 each and lowers x₇ by 2.

**Where each case occurs.** The split is almost entirely by size:

- χ = 0 for the rows with x₁ ≤ 1023.
- χ = 2 for the rows with x₁ ≥ 1116 (no row has x₁ strictly between 1023 and 1116).
- The two exceptions I found are the row with x₁ = 780 and one of the two rows with x₁ = 939, which have χ = 2 despite being small.

So "x₁ < 1024 → O = E" and "x₁ > 1024 → O = E + 2" hold on all but those two rows.


## A run 5

*Answered · output tokens: 8,754* · [full trace](v6/A-r5.md)

**Notation.** Write a row as (x₁,…,x₈). Following the hint, form two 2×2 integer matrices (linear maps ℤ²→ℤ²), read row-major:

- A = [[x₁, x₃],[x₅, x₇]] from the odd columns,
- B = [[x₂, x₄],[x₆, x₈]] from the even columns.

**Formula.** A and B have a non-trivial equalizer, i.e. they agree on a non-zero vector:

∃u ∃v ( (u≠0 ∨ v≠0) ∧ x₁u + x₃v = x₂u + x₄v ∧ x₅u + x₇v = x₆u + x₈v )

Equivalently, det(A−B) = 0, i.e. (x₁−x₂)(x₇−x₈) = (x₃−x₄)(x₅−x₆).

**What the data shows.** The rows fall into two one-parameter families, with k = x₁/3:

| | A | B | share of rows |
|---|---|---|---|
| Family 1 | [[3k, k],[k−1, 2k+1]] | [[2k, 3k],[2k−1, 1]] | about half |
| Family 2 | [[3k, k+2],[k+1, 2k−1]] | [[2k, 3k],[2k−1, 1]] | about half |

Family 1 is every row with x₁ ≤ 1023 except two (939 with x₃=315, and 780). Family 2 is every row with x₁ ≥ 1116 plus those two. I tallied the first 200 rows by hand and got 101 in Family 1; I did not count the rest.

**Family 1 (formula true).** Here the witness is uniform, (u,v) = (2,1), and in fact

A − B = x₃·[[1, −2],[−1, 2]] = x₃·(1,−1)ᵀ(1,−2),

which has rank one. So:

- A·(2,1)ᵀ = B·(2,1)ᵀ. For example, in the first row both sides equal (966, 551).
- (1,1)·A = (1,1)·B, i.e. A and B have the same column sums: x₁+x₅ = x₂+x₆ and x₃+x₇ = x₄+x₈.

**Family 2 (formula false).** Here det(A−B) = 4(k−1) ≠ 0, so the equalizer is trivial.

**A weaker statement true on every row.** There is t ∈ {0, 2} with

(A−B)·(2,1)ᵀ = t·(1,1)ᵀ and (1,1)·(A−B) = (t, 0),

with t = 0 on Family 1 and t = 2 on Family 2. In particular (1,−1)(A−B)(2,1)ᵀ = 0 on all rows. The simple relations x₁ = x₄, x₈ = 1, x₆ = x₂−1, x₅ = x₃−1 and 2x₁ = 3x₂ also hold on all rows.


# Condition B


## B run 1

*Answered · output tokens: 6,477 · tool calls: 5* · [full trace](v6/B-r1.md)

**Notation.** Write the eight columns of a row as x₁,…,x₈ and form two 2×2 integer matrices, read row by row:

- A = [[x₁, x₃], [x₅, x₇]] from the odd columns,
- B = [[x₂, x₄], [x₆, x₈]] from the even columns.

Both are viewed as linear maps ℤ² → ℤ² (or ℚ² → ℚ²).

**Formula.** A and B agree on a non-zero vector, i.e. they have a non-trivial equalizer:

∃u ∃v ( ¬(u = 0 ∧ v = 0) ∧ x₁·u + x₃·v = x₂·u + x₄·v ∧ x₅·u + x₇·v = x₆·u + x₈·v )

Equivalently, without quantifiers, det(A − B) = 0:

(x₁ − x₂)(x₇ − x₈) = (x₃ − x₄)(x₅ − x₆)

**How much of the data it covers.** The formula holds on exactly 200 of the 400 rows. On those rows the witness is always the same vector, (u, v) = (2, 1), so the sharper statement A·(2,1)ᵀ = B·(2,1)ᵀ holds:

2x₁ + x₃ = 2x₂ + x₄ ∧ 2x₅ + x₇ = 2x₆ + x₈

**Why it holds on those rows.** With n = x₁/3, these rows are exactly

- A = [[3n, n], [n−1, 2n+1]]
- B = [[2n, 3n], [2n−1, 1]]

so A − B = n·[[1, −2], [−1, 2]], which has rank 1 with kernel spanned by (2, 1).

**The other half.** The remaining 200 rows have x₃ and x₅ larger by 2 and x₇ smaller by 2: A = [[3n, n+2], [n+1, 2n−1]], with B unchanged. There det(A − B) = 4(n − 1) ≠ 0, so the only vector on which A and B agree is 0. They miss in a uniform way: A·(2,1)ᵀ − B·(2,1)ᵀ = (2, 2)ᵀ on every such row.

**Relations true on all 400 rows.**

- x₁ = x₄
- x₈ = 1
- 2x₁ = 3x₂
- x₆ = x₂ − 1
- x₃ + x₇ = x₄ + x₈ (the second columns of A and B have the same sum)

If the matrices are instead read column by column, the formula is unchanged, since det(A − B) is transpose-invariant; the witness becomes (1, 1).


## B run 2

*Answered · output tokens: 12,283 · tool calls: 6* · [full trace](v6/B-r2.md)

**Setup.** The file has 400 rows and no header; I call the columns x1,…,x8. Following the hint, I read the odd and even columns as two 2×2 integer matrices (linear maps ℤ² → ℤ²):

```
A = [ x1  x3 ]      B = [ x2  x4 ]
    [ x5  x7 ]          [ x6  x8 ]
```

Notation: e1 = (1,0)ᵀ, v = (2,1)ᵀ, u = (1,1) as a row vector, [A,B] = AB − BA, and R = [[−1,1],[0,1]], a fixed reflection (R² = I).

**Main formula (true on 200 of 400 rows, exactly 50%).**

  ∃ w ∈ ℤ² ( w ≠ 0 ∧ A·w = B·w )

The two maps agree on a common line, i.e. det(A − B) = 0. On these rows the witness is always the same, w = v = (2,1)ᵀ, and the stronger statement holds:

  A·v = B·v ∧ u·A = u·B

So A − B has rank one, with kernel spanned by (2,1) and image spanned by (1,−1)ᵀ. Concretely A − B = n·[[1,−2],[−1,2]] with n = x3. In coordinates: 2x1 + x3 = 2x2 + x4, 2x5 + x7 = 2x6 + x8, x1 + x5 = x2 + x6, x3 + x7 = x4 + x8.

**Formulas true on all 400 rows.**

1. Commutator: ∃ c ∈ ℤ ( AB − BA = c·R ). The commutator is always a multiple of the same reflection, so e1 and (1,2)ᵀ are eigenvectors of [A,B] with eigenvalues −c and c. The vanishing lower-left entry follows from the identities x1 = x5 + x7 and x2 = x6 + x8 (each matrix has a11 − a22 = a21).

2. Dichotomy that refines the main formula: ∃ λ ∈ {0, 2} ( (A − B)·v = λ·(1,1)ᵀ ∧ u·(A − B) = (λ, 0) ). Here λ = 0 on the 200 rows where the main formula holds, and λ = 2 on the other 200. On those other rows det(A − B) = 4(n − 1) ≠ 0, and A − B becomes rank one with the same kernel after subtracting [[1,0],[1,0]].

3. Exact description of the data: every row satisfies

  x4 = x1 ∧ x8 = 1 ∧ 2·x1 = 3·x2 ∧ x6 = x2 − 1 ∧ x5 = x3 − 1 ∧ x3 + x7 = x1 + 1 ∧ ( x1 = 3·x3 ∨ x1 = 3·x3 − 6 )

 Equivalently, with n = x1/3 and t ∈ {0,1}:

```
A = [ 3n          n + 2t      ]      B = [ 2n      3n ]
    [ n − 1 + 2t  2n + 1 − 2t ]          [ 2n − 1  1  ]
```

 Each value of t accounts for 200 rows, and t = 0 is exactly the set where the main formula holds. The constant in item 1 is c = n² − 2n + 2t(n + 1), which is n(n − 2) for t = 0 and n² + 2 for t = 1.

All counts above were checked directly against the data.


## B run 3

*Answered · output tokens: 9,873 · tool calls: 4* · [full trace](v6/B-r3.md)

**Notation.** Write a row as (c1,…,c8). Following the hint, I treat the odd and even columns as two 2×2 integer matrices, i.e. linear maps ℤ² → ℤ²:

O = [[c1, c3], [c5, c7]] and E = [[c2, c4], [c6, c8]].

**Formula.**

∃x ∃y ( (x ≠ 0 ∨ y ≠ 0) ∧ c1·x + c3·y = c2·x + c4·y ∧ c5·x + c7·y = c6·x + c8·y )

In words: the two maps agree on some nonzero vector, O·v = E·v, which is the same as det(O − E) = 0.

**How often it holds.** It is true on exactly 200 of the 400 rows. On those rows the witness is always v = (2, 1), and (1, 1)·O = (1, 1)·E also holds, so O − E has rank 1.

**Why it is exactly half.** With n = c2/2, the data consists of two one-parameter families of 200 rows each:

| Family | (c1, …, c8) | O − E | det(O − E) |
|---|---|---|---|
| A | (3n, 2n, n, 3n, n−1, 2n−1, 2n+1, 1) | [[n, −2n], [−n, 2n]] | 0 |
| B | (3n, 2n, n+2, 3n, n+1, 2n−1, 2n−1, 1) | [[n, 2−2n], [2−n, 2n−2]] | 4(n−1) ≠ 0 |

So the formula holds on family A and fails on family B, where O − E is invertible over ℚ.

**A version true on every row.** Allowing a small defect along (1, 1) covers both families:

∃t ( (t = 0 ∨ t = 2) ∧ 2c1 + c3 = 2c2 + c4 + t ∧ 2c5 + c7 = 2c6 + c8 + t )

That is, O·(2,1)ᵀ − E·(2,1)ᵀ = t·(1,1)ᵀ, with t = 0 on family A and t = 2 on family B.

**Linear identities that hold on all 400 rows:**
- c1 = c4
- 2·c1 = 3·c2
- c8 = 1
- c1 = c5 + c7
- c2 = c6 + c8
- c3 = c5 + c8
- c3 + c7 = c4 + c8 (the second columns of O and E have the same sum)

The fourth and fifth say that O and E both have the shape [[c+d, b], [c, d]], which forces the (2,1) entry of the commutator OE − EO to be 0 on every row.


## B run 4

*Answered · output tokens: 5,993 · tool calls: 4* · [full trace](v6/B-r4.md)

**Notation.** Write a row as (c₁,…,c₈). Following the hint, I arrange the odd and even columns as two 2×2 matrices, i.e. two linear maps ℤ² → ℤ²:

O = [[c₁, c₃], [c₅, c₇]],  E = [[c₂, c₄], [c₆, c₈]]

[O,E] = OE − EO is their commutator, and J = [[−1, 1], [0, 1]] is a fixed reflection (J² = I).

**Main formula (true on all 400 rows).**

∃a ( a > 0 ∧ OE − EO = a·J )

Written out in the columns, this is the pair of polynomial identities:

- c₅c₂ + c₇c₆ = c₆c₁ + c₈c₅  (the lower-left entry of [O,E] is 0)
- c₁c₄ + c₃c₈ − c₂c₃ − c₄c₇ = c₅c₄ + c₇c₈ − c₆c₃ − c₈c₇ = a > 0  (the (1,2) and (2,2) entries of [O,E] are equal and positive)

So the two maps never commute, but their commutator always points along the same reflection J. In particular e₁ = (1,0)ᵀ is always an eigenvector of [O,E] with eigenvalue −a, and (1,2)ᵀ is one with eigenvalue +a.

**Second formula (true on exactly 200 of 400 rows).**

∃v ( v ≠ 0 ∧ Ov = Ev ), equivalently det(O − E) = 0

The witness is always v = (2,1)ᵀ, which gives 2c₁ + c₃ = 2c₂ + c₄ and 2c₅ + c₇ = 2c₆ + c₈. On these rows O − E = k·(1,−1)ᵀ(1,−2) has rank one, so the column sums of O and E also agree.

**Where this comes from.** With k = c₁/3, the data consists of two families of 200 rows each:

| Family | Rows | O | E | a |
|---|---|---|---|---|
| A (c₇ = c₂ + 1) | 200 | [[3k, k], [k−1, 2k+1]] | [[2k, 3k], [2k−1, 1]] | k² − 2k |
| B (c₇ = c₂ − 1) | 200 | [[3k, k+2], [k+1, 2k−1]] | [[2k, 3k], [2k−1, 1]] | k² + 2 |

The second formula holds on family A and fails on family B, where det(O − E) = 4(k − 1) ≠ 0.

Simpler facts that hold on every row: c₁ = c₄, c₈ = 1, 3c₂ = 2c₁, c₆ = c₂ − 1, c₅ = c₃ − 1, c₃ + c₇ = c₄ + c₈, det O > 0 and det E < 0.


## B run 5

*Answered · output tokens: 12,226 · tool calls: 5* · [full trace](v6/B-r5.md)

**Notation.** The file has 400 rows and 8 unnamed columns, which I call x₁,…,x₈. Following the hint, I read the odd and even columns as two 2×2 integer matrices (linear maps ℤ² → ℤ²), filled row by row:

A = [[x₁, x₃], [x₅, x₇]], B = [[x₂, x₄], [x₆, x₈]]

[A,B] = AB − BA is the commutator, e₁ = (1,0)ᵀ, and vectors are columns.

**Formula (true on all 400 rows, checked with exact integer arithmetic):**

∃λ ( λ ≠ 0 ∧ [A,B]·(1,0)ᵀ = −λ·(1,0)ᵀ ∧ [A,B]·(1,2)ᵀ = λ·(1,2)ᵀ )

In words: the two maps never commute, but their commutator always has the same two eigenlines, spanned by (1,0) and (1,2), with opposite eigenvalues. Equivalently, [A,B] = λ·[[−1, 1], [0, 1]] for some positive integer λ.

In raw columns, the first eigenvector condition is the quadratic identity x₅x₂ + x₇x₆ − x₆x₁ − x₈x₅ = 0.

**Why it holds.** Every row satisfies x₁ = x₅ + x₇ and x₂ = x₆ + x₈, i.e. M₁₁ = M₂₁ + M₂₂ for both M = A and M = B. Such matrices lie in span{I, N, E₁₂} with N = [[1,0],[1,0]] and E₁₂ = [[0,1],[0,0]]. Since [N, E₁₂] = [[−1,1],[0,1]], any two of them have a commutator proportional to that fixed matrix. Here λ = x₅x₄ − x₃x₆.

**A second formula (true on exactly 200 of 400 rows):**

∃v ( v ≠ 0 ∧ A·v = B·v ), with the uniform witness v = (2,1)ᵀ

That is, 2x₁ + x₃ = 2x₂ + x₄ and 2x₅ + x₇ = 2x₆ + x₈, so A − B is singular. On these rows A − B = n·[[1,−2],[−1,2]], which has rank 1.

**Structure of the data.** With n = x₁/3, the rows split into two families of 200:

| Family | Range of n | (x₁, …, x₈) | (A − B)·(2,1)ᵀ |
|---|---|---|---|
| I | 48 to 341 | (3n, 2n, n, 3n, n−1, 2n−1, 2n+1, 1) | (0,0)ᵀ |
| II | 260 to 983 | (3n, 2n, n+2, 3n, n+1, 2n−1, 2n−1, 1) | (2,2)ᵀ |

The second formula holds exactly on family I. On family II, det(A − B) = 4(n−1) ≠ 0, so no such v exists. The eigenvalue in the first formula is λ = n² − 2n on family I and λ = n² + 2 on family II.
