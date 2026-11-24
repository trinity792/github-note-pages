---
title: Quiz Bank Analysis
Content Type: Complementary Note
Content Area: Discrete Mathematics and Probability
description: "Compares question families across CS70 Quizzes 0-9, their relationships to course notes, homework, and discussions, recurring construction patterns, practice priorities, and answer-key caveats."
pinned: false
Date Published: October 7, 2026
Last Updated: November 24, 2026
Status: Updating
---
# CS70 quiz bank: differences within each topic

Quiz-version review updated November 24, 2026. Scope: **Quizzes 0-9**, all ten time/DSP versions and their solution documents per quiz, for **200 official PDFs and 21 topic sections** (Secret Sharing & ECCs remains one combined section). Quiz 8 was added November 19 and Quiz 9 on November 24. Each DSP version duplicates an ordinary version: Quiz 0 → 9am; Quiz 1 → 1pm; Quiz 2 → 10am; Quiz 3 → 1pm; Quiz 4 → 3pm; Quiz 5 → 4pm; Quiz 6 → 9am; Quiz 7 → 2pm; Quiz 8 → 12pm; **Quiz 9 → 1pm**. That leaves nine distinct full versions per quiz. The separate Graphs and Countability/Computability Markdown mocks remain supplementary practice; the official PDFs supply the format and question-selection evidence.

**Main finding:** CRT and direct proofs mostly vary the inputs to a stable method. Proof techniques and induction vary the method itself. Logic and modular arithmetic preserve a recurring format while changing the conceptual traps. RSA combines routine setup and inverse computation with a genuinely variable conceptual question. Quiz 4 adds a stable three-part polynomial format and more varied secret-sharing constructions; ECC questions change what the receiver knows about error locations, and their final subpart depends on earlier answers. Quiz 5 has a stable Graphs format but nine different Graph Induction claims, spanning induction on dimension, edges, vertices, distance, and ladder size. Quiz 6 combines varied countability classifications with a stable halting-reduction proof method. Quiz 7 has stable counting slots, more varied constrained assignments, and probability questions whose main challenge is choosing the right complement and sample space.

Quiz 8 adds three sections with recurring question families whose letter positions change. Conditional probability mostly changes numbers and the target event; independence changes which events overlap and whether their probabilities factor; inclusion-exclusion keeps a three-bin template while the union-bound question changes the family of events being counted.

Quiz 9 keeps the same question order across versions. The largest change is what one indicator counts in the expectation section. In the joint-distribution section, the sum follows one of two standard laws, and the table can support either independence verdict.

These are observations about this bank, not a guarantee of future exam questions. The local Midterm 1 Logistics document describes topic questions in quiz format, separate synthesis questions, and coverage through Stable Matching. That older scope applies to the Midterm 1 guidance below; it does not establish exam coverage or thresholds for Quizzes 6-9. Stable Matching still has no official quiz in this bank, and quiz practice alone does not supply full synthesis preparation.

---

## Topic-by-topic comparison
The table summarizes the printed quiz thresholds and the amount of method variation to prepare for.

| Topic | Bank threshold | Variation across versions | Preparation implication |
|---|---|---|---|
| Direct proofs | 2 of 3 | Low–moderate: parity, divisibility chains/products, polynomial divisibility | Learn the definition-to-factorization structure; practice changed hypotheses and target divisors. |
| Propositional logic | 4 of 6 | Moderate: fixed tasks, changing formulas and quantifier behavior | Practice translation, truth evaluation, classification, and equivalence separately. |
| Proof techniques | 2 of 2 | High: uniqueness, contraposition, contradiction, cases, biconditionals, disproof | Recognize which method fits before beginning algebra. |
| Induction | 1 of 1 | Very high: inequalities, sums, recurrences, divisibility, games | Cover each family; one successful induction proof does not cover the topic. |
| Modular arithmetic | 4 of 5 | Moderate–high: stable five slots, several interchangeable subtypes | Practice every subtype, especially cancellation, existence, and inverses. |
| CRT | 1 of 1 | Low: three congruences in every version | Build speed and arithmetic reliability; verify the final residue. |
| RSA | 2 of 3 | Low for setup/inverses; high for modifications/security | Separate message modulus, inverse modulus, correctness, and security. |
| Polynomials | 3 of 3 | Low–moderate: quadratic interpolation, degree/root reasoning, finite-field exponent reduction | Master all three families; preserve the value at zero and check nonzero-polynomial assumptions. |
| Secret Sharing & ECCs | 3 of 4 | High for access structures; moderate for ECC variants; final part uses earlier answers | Distinguish known and unknown error locations, model authorization rules, and check the final line against all three evaluations. |
| Graphs | 4 of 5 | Moderate: two true/false questions, two computations, and one changing short proof | Separate vertex/edge/degree counts; practice parity, complements, and strict planar bounds. |
| Graph Induction | 1 of 1 | Very high: nine claims with different parameters and constructions | Identify the smaller object, preserve the hypotheses, and cover all cases when restoring it. |
| Countability | 4 of 5 | Moderate-high: fixed classification format; coefficient sets, function spaces, and constraints change | Distinguish finite descriptions, integer parameters, free real parameters, and unrestricted infinite choices. |
| Computability | 1 of 1 | Moderate: stable halting reduction; target event, input handling, and answer polarity change | Construct the wrapper and explain both halting cases; practice suppression and two-input behavior. |
| Counting | 4 of 5 | Low for (a-c); higher for constrained (d) and relative-position (e) | Master the three routine slots, then distinguish roles, order, adjacency, and complements. |
| Probability Spaces | 4 of 5 | Moderate-high for complements and sample spaces; low for the unfair-die template | Define equally likely outcomes, count the complement carefully, and separate replacement from independence. |
| Conditional Probability & Bayes | 2 of 2 | Low: recover an intersection and condition on at least one arrival; order changes | Identify the conditioning event and the requested person; master both families. |
| Independence & the Product Rule | 3 of 4 | Low for products and fixed empty bins; moderate for two independence decisions | Compute the marginals and intersection; independent trials do not make every derived pair of events independent. |
| Inclusion-Exclusion & the Union Bound | 2 of 3 | Low for two-event unions and three-bin inclusion-exclusion; higher for union-bound event selection | Distinguish an exact probability from a bound; index events by bins, subsets of bins, or subsets of people. |
| Random Variables & Discrete Distributions | 3 of 4 | Fixed slots for support size, a transformed distribution, and a named law with a point probability | Group outcomes with the same value. Identify the counted event or the event that stops the trials. |
| Expectation & Linearity | 2 of 2 | High variation in indicator choice and in the second variable of a sum | Define one indicator in words, count its possible positions or pairs, and compute each component mean separately. |
| Joint Distributions & Independence of RVs | 3 of 4 | Two sum laws and one recurring binary table with both independence verdicts | Check the sum-law assumptions, read the requested marginal, and justify the verdict from the table. |

Thresholds above are printed in these quizzes; they are not independently confirmed midterm thresholds.

---

## Quiz 0 — Direct proofs

All versions have three proofs, with consistent roles:

| Slot | What changes | What remains the same |
|---|---|---|
| (a) Parity | Odd/even hypothesis; linear or quadratic expression; odd/even conclusion | Substitute the parity definition and factor into twice an integer, with an extra one for oddness. |
| (b) Divisibility | Common divisor versus a chain of divisibility; sums/differences versus products/squares | Introduce a separate integer witness for each divisibility assumption, substitute, and factor out the target divisor. |
| (c) Polynomial divisibility | Divisibility assumption, polynomial, and target divisor | Substitute the multiple from the hypothesis, expand, and extract the divisor requested in the conclusion. |

The meaningful change is often **what must be factored out**, rather than the numerical coefficients. In (b), 9am uses transitivity; 12pm asks for a square divisor of a product; 2pm combines a divisibility chain with a product divisor; 4pm asks about a difference of squares. In (c), the hypothesis and conclusion need not use the same divisor: some versions go from divisibility by 4 to divisibility by 8, or from 3 to 9.

Practice: 9am as a baseline, then 12pm and 2pm for structural changes. Use 5pm(c) for a changed target divisor. A finished proof should identify the integer witnesses and explain why the final multiplier is an integer.

---

## Quiz 1 — Propositional logic

The six slots are highly stable:

1. Translate English to logic or logic to English.
2. Evaluate a formula at specified truth values.
3. Classify a formula as always true, always false, or sometimes either; 2pm uses a quantified formula here.
4. Classify a quantified formula.
5. Test propositional equivalence.
6. Test quantified equivalence.

**Translation differences:** some statements are conditional, some negate a universal claim, and some require nested quantifiers. “Not every student who studies passes” is different from “Every student who studies fails.” The 9am course-taking statement requires a possibly different course for each student. The 1pm translation is of a false mathematical statement: translating faithfully is a different task from deciding whether the statement is true.

**Truth-value differences:** false antecedents, negation scope, and the position of conjunction/disjunction change the outcome. An implication and its contrapositive are equivalent, but their disjunction need not be a tautology.

**Quantifier differences:** 1pm(f) tests whether two existential witnesses must be the same element. 2pm(c) tests whether a universal quantifier distributes over “or.” A two-element domain with one element satisfying only the first predicate and the other satisfying only the second is a reusable countermodel for both traps.

Practice: 9am, 1pm, and 2pm give substantial variety. For a claimed equivalence, use valid transformations or a complete truth table; for non-equivalence, one counterexample suffices. For “could be either,” produce both a true model and a false model.

---

## Quiz 1 — Proof techniques

This section is substantially less predictable than logic.

| Family | Versions / subparts | Main distinction to master |
|---|---|---|
| Existence and uniqueness | (a) at 9am, 11am, 12pm, 1pm, 2pm, 3pm | Exhibit a solution and separately prove that every solution equals it. Some identities hold for every parameter; some solutions depend on a fixed parameter. |
| Contraposition | 10am(a), 5pm(a,b), 9am(b) | Correctly negate “or,” inequalities, and divisibility before using definitions. |
| Contradiction | 4pm(a) | Combine the hypothesis with the negation of the conclusion to force an impossibility. |
| Biconditional | 11am(b) | Prove both directions; factorization helps in the reverse direction. |
| Cases / direct parity reasoning | 1pm(b), 10am(b), 3pm(b) | Choose exhaustive residue/parity cases or derive parity from a product. |
| Disprove a universal | 12pm(b), 4pm(b) | One counterexample suffices; the prime 2 is an important edge case. |
| Disprove an existential | 2pm(b) | Prove no candidate works; a single failed candidate does not disprove existence. |

Practice: at least one uniqueness problem, 10am(a), 11am(b), 2pm(b), and 4pm(a,b). The efficient first step is to write the proof obligation in words: “both directions,” “one counterexample,” “all candidates fail,” or “existence plus uniqueness.”

---

## Quiz 2 — Induction

This has the broadest range of problem structures in the bank.

| Family | Versions | What the induction step actually needs |
|---|---|---|
| Inequalities | 9am, 10am | Apply the hypothesis, then justify an additional comparison to reach the next target; the lower bound on the index matters. |
| Explicit finite sum | 11am | Split off the next summand, substitute the hypothesis, and match the next closed form. |
| Game strategy | 12pm, 5pm | Choose a decreasing measure and prove a move works against every opponent response. |
| Recursive sequence divisibility | 1pm | Expand the recurrence and factor out the expression appearing in the induction hypothesis, together with the extra needed factor. |
| Exponential divisibility | 2pm | Rewrite the next expression as a multiple of the previous expression plus an obviously divisible term. |
| Sum involving a recurrence | 3pm | Split off the next term, use the sum hypothesis, and then use the recurrence. |
| Second-order recurrence closed form | 4pm | Check two base cases and make both preceding instances available in the hypothesis. |

The two games are also meaningfully different. At 12pm, the useful measure is the size of an even pile on Alice’s turn; her move forces either an immediate loss for Zoe or a smaller even pile when Alice next plays. At 5pm, the measure is the smaller pile on Alice’s turn; she equalizes the piles and handles the possibility that Zoe empties one pile separately.

Practice: one inequality; 11am; 1pm or 2pm for divisibility (ideally both); 3pm; 4pm; and both games. For each, identify the induction variable, exact hypothesis, base case(s), and the line that uses the hypothesis. Memorizing the base/hypothesis/step headings is insufficient without that last connection.

---

## Quiz 2 — Modular arithmetic

| Slot | Variants appearing in the bank | Main pitfall |
|---|---|---|
| (a) Large powers | Short cycles, bases congruent to 1 or −1, last digits | Reduce using a justified cycle; last digits mean a power-of-ten modulus. |
| (b) Arithmetic | Products, differences, powers, mixtures | Reduce intermediate values and convert the final answer to the requested nonnegative range. |
| (c) Reasoning from residues | Impossible square residues; divisibility of powers; evaluating an expression from a known congruence | These are three different methods: exhaustive residue cases, prime factors, or substitution. |
| (d) Short proof | Cancellation with a smaller modulus; addition/multiplication compatibility; inconsistent congruences | Dividing both sides may require changing the modulus. Inconsistent systems can be compared modulo a common divisor. |
| (e) Inverses / equations | Solve a linear congruence; count invertible residues; find self-inverse residues | No inverse does not imply no solutions. Several solutions can exist. |

Representative contrast: 10am(e) has multiple solutions and requests N/A because uniqueness is required; 3pm(e) has a unique solution. For self-inverse residues, test whether the square is congruent to 1; merely having an inverse is insufficient.

Practice: 9am, 10am, 12pm, 3pm, and 4pm together cover the main families. Before solving a linear congruence, check the gcd of its coefficient and modulus. Before a modular proof, translate congruence into divisibility of a difference.

---

## Quiz 3 — Chinese Remainder Theorem

All nine distinct versions ask for the smallest natural number satisfying three congruences. All use pairwise coprime moduli. Changes include:

- The remainders and moduli, which alter the inverses and arithmetic.
- Composite individual moduli, such as 4, 8, 9, or 10. CRT requires pairwise coprimality, not individual primality.
- An unreduced remainder at 12pm: 4 modulo 3.
- The size of the final modulus and intermediate sum.

Practice: 4pm for a smaller example, 12pm for normalization, and 5pm for composite moduli. After producing a solution, reduce it modulo the product and check all three original congruences. Once this is reliable, further versions mainly train arithmetic fluency.

---

## Quiz 3 — RSA

| Slot                        | What changes                                                                                               | Preparation implication                                                                                          |
| --------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| (a) Setup                   | Public key and encryption; encryption and decryption; or public key and secret information                 | Know the roles of all parameters. Several versions require two answers for credit.                               |
| (b) Private exponent        | Numerical primes and public exponent; length of the Euclidean computation                                  | Compute the inverse modulo the product of the primes minus one each, then normalize and verify it.               |
| (c) Conceptual modification | Add to a private/public exponent, shift ciphertext, publish the totient, or double the encryption exponent | Trace decryption and reason about available public information. Correctness and security are separate questions. |

The recurring distinction is between **the modulus for messages**, the product of the primes, and **the modulus used in the course’s inverse calculation**, the product of one less than each prime.

Practice: 1pm for routine setup and inverse computation; 4pm(b) for a negative Bézout coefficient; 12pm(c) for a reversible public shift; 2pm(c) for disclosure of the inverse modulus; 5pm(c) for a broken encryption change. All security claims here use the course’s stated RSA assumptions.

### Substantive answer-key issue: 11am RSA(c)

The solution says replacing the private exponent 27 with 47, for primes 5 and 11 and public exponent 3, breaks correctness because 3·47 is not congruent to 1 modulo 40. That conclusion is incorrect as a statement about recovering messages.

The new combined exponent is 141. It is congruent to 1 modulo both 4 and 10. For a nonzero residue modulo 5 or 11, Fermat’s little theorem therefore gives that raising it to the 141st power leaves it unchanged; a zero residue stays zero. CRT then gives recovery of every message modulo 55. This uses course-level FLT and CRT and does not require a new theorem. An exhaustive check of the 55 message residues independently confirmed the result.

The inverse condition modulo 40 is sufficient for correctness, but failing that condition alone does not establish incorrectness. This discrepancy is worth asking course staff about before using that subpart as a model answer.

There are also smaller transcription mistakes: Quiz 0 5pm(a) ends by saying “odd” although its factorization and requested conclusion are even; Quiz 2 2pm’s induction solution changes a plus sign to a minus sign in its final substitution. The valid exponential decomposition retains the plus sign.

---

## Quiz 4 — Polynomials

Every version has three questions, and the printed pass threshold is **3 of 3**. The structure is unusually stable, but each slot tests a different skill.

| Slot                                 | What changes                                                                                                                          | What remains the same / main pitfall                                                                                                                                                        |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| (a) Lagrange interpolation           | Prime field, three input/output pairs, and which basis polynomial is supplied                                                         | Find a polynomial of degree at most 2 using Lagrange interpolation; expand and reduce every coefficient into the requested range.                                                           |
| (b) Degree, roots, and interpolation | Sum, difference, or product; exact degrees versus degrees inferred from interpolation; root bound versus number of determining points | Find the relevant degree first, then distinguish “at most degree-many roots” from “degree plus one distinct inputs determine the polynomial.” The root bound requires a nonzero polynomial. |
| (c) Equivalent polynomial functions  | Prime field, large exponents, and coefficients needing reduction                                                                      | Produce a degree-below-field-size polynomial with the same value at every field element, including zero.                                                                                    |

### Interpolation: mostly arithmetic variation

All nine distinct versions give three points, exactly one zero output, and one basis polynomial associated with a nonzero output. Thus you only need to construct **one additional nonzero-weight basis polynomial**; the basis term weighted by zero can be skipped. The method is unchanged even when the inputs are unevenly spaced, such as 2, 5, 7 at 1pm or 2, 6, 10 at 3pm.

Practice: 10am(a) for inputs including zero, then 1pm(a) or 3pm(a) for less convenient denominators. In each case, check the supplied and constructed basis polynomials at all three inputs, then check the final interpolant against the original points. Division here means multiplication by a modular inverse.

### Degree reasoning: the wording changes the task

| Family | Versions, part (b) | Skill to distinguish |
|---|---|---|
| Root bound for a sum or difference | 9am, 11am, 2pm | Unequal exact degrees cannot cancel at the top; degree bounds alone require care about cancellation and the zero polynomial. |
| Root bound for a product | 10am, 12pm, 4pm | Degrees add over a field; distinct roots of a product form the union of the factors' root sets. |
| Number of points for reconstruction | 1pm, 3pm | Find the sum/product degree and then add one, using distinct input values. |
| Known root count combined with interpolation | 5pm | A known number of roots does not determine the degree of that factor. Count the union of root sets, subject to the nonzero-polynomial caveat below. |

Do not automatically carry the finite field from part (a) into an independent part (b): most (b) questions do not name a field, while 4pm(b) explicitly names GF(11). A field must have enough distinct inputs for an interpolation claim, and cannot contain more distinct roots than it has elements.

### Reducing exponents: preserve the value at zero

Use the identity xᵖ = x as an equality of functions on GF(p). For a positive exponent m, the equivalent exponent is **1 + ((m − 1) mod (p − 1))**. This leaves a positive exponent between 1 and p − 1. Constants remain constants, and coefficients are reduced modulo p.

Every version includes a positive exponent divisible by p − 1. It reduces to **p − 1, not zero**. Replacing that power by 1 would change the value at x = 0. For example, in 1pm(c), x²⁸ over GF(5) reduces to x⁴, not 1.

Practice: 1pm(c), 3pm(c), and 12pm(c) cover coefficient reduction, exponents divisible by p − 1, and a term that already has low degree. These questions concern identical evaluations on the field, not equality of formal coefficient lists.

---

## Quiz 4 — Secret Sharing & ECCs

Every version has four questions with a printed pass threshold of **3 of 4**. Parts (a) and (b) rotate ECC tasks; part (c) designs a secret-sharing scheme; part (d) reconstructs a line from answers to earlier parts. Unlike Quiz 3's explicitly independent RSA subparts, **part (d) depends on earlier answers**.

### ECCs: identify what information the receiver has

For a message represented by a polynomial of degree at most d, the basic point requirement is d + 1. With r erasures or corrupted values at known locations and t corruptions at unknown locations, guaranteed recovery requires **N ≥ d + 1 + r + 2t** distinct transmitted evaluation points. If the question instead calls the original message an n-point or n-packet message, use **N ≥ n + r + 2t**, with n = d + 1.

| Variant | Versions / subparts | What changes in the reasoning |
|---|---|---|
| Minimum transmission length | 9am(a), 1pm(a), 2pm(a), 3pm(a), 4pm(a) | Some give message length, while others give polynomial degree. Avoid the off-by-one conversion. |
| Known versus unknown error locations | 10am(a), 11am(a), 3pm(b), 4pm(b) | Known bad points can be discarded. A supplied error-locator polynomial identifies bad locations and changes the redundancy requirement. |
| Maximum correctable errors | 12pm(a) | Subtract the erasures and required message points, then divide the remaining redundancy by two and round down. |
| Enough redundancy / fewer errors than budgeted | 9am(b), 12pm(b), 1pm(b), 2pm(b), 5pm(b) | Test a worst-case recovery guarantee. “Not guaranteed” does not mean recovery fails in every instance; fewer errors than budgeted are allowed. |
| Berlekamp–Welch polynomial degrees | 10am(b), 11am(b) | The error-locator degree is the error budget t; Q = PE has degree at most d + t. The received values in 11am(b) do not require running the whole decoder. |
| Infer original message length | 5pm(a) | The intended answer assumes the sender used minimum redundancy; see the wording caveat below. |

Practice: 10am(a,b), 11am(a), 12pm(a,b), and 3pm(b). These cover the main conceptual changes more efficiently than repeating several minimum-length computations.

### Secret sharing: the access rule changes the construction

Part (c) requires all requested subanswers to be correct. Depending on the version, these include the polynomial count, degree(s), and number of points held by each role. Start by translating the story into **AND**, **OR**, and threshold conditions before selecting polynomials.

| Access structure | Versions, part (c) | Construction pattern |
|---|---|---|
| One ordinary threshold | 1pm: any three of five curators | One polynomial of degree at most 2; one distinct nonzero evaluation per person. |
| Weighted participants, one polynomial | 10am: president plus one officer, or three officers; 11am: Verity plus one friend, or all four friends | Give the privileged participant multiple distinct evaluations. Choose the threshold so every authorized group reaches it and every unauthorized group stays below it. |
| All groups required | 9am: all five stations, each with a local threshold | A top-level polynomial requires one recovered share per group; separate lower-level polynomials protect those group shares. |
| Required individual plus group(s) | 12pm: driver and three passengers; 3pm: professor and both student groups | Give the individual one top-level share and split each other top-level share within its group. |
| Two groups with different thresholds | 2pm: airports and pilots | Separate lower-level polynomials implement the two thresholds. The prompt counts Professor Hug among the pilots, so the pilot threshold is 41, including him. |
| Two alternative routes to the same secret | 4pm: three archivists, or supervisor plus two technicians | Independent random sharing constructions encode the same secret, with a nested construction for the second route. Check unauthorized coalitions spanning both routes. |
| Leadership alternative with a shared group contribution | 5pm: two co-presidents, or one co-president plus seven officers | Two leaders each hold a top-level share; the officers jointly recover a third. Officers alone still have only one top-level share. |

For a threshold of t distinct evaluations, use a random polynomial of degree **at most t − 1**, fixing its constant term and choosing the remaining coefficients independently and uniformly. The leading coefficient may be zero; forcing it to be nonzero can break the usual perfect-secrecy argument. Keep participant inputs nonzero and distinct within each polynomial, and choose a sufficiently large field.

The important test is not only whether authorized groups reconstruct the secret. Also check whether an unauthorized coalition, including one pooling shares across groups, learns anything. A design that merely “seems to need enough people” is not sufficient.

For guided preparation, Discussion 4, Problem 6, develops weighted, alternative-route, and nested sharing before these quiz variants.

Practice in increasing structural variety: **1pm(c) → 10am(c) → 12pm(c) → 3pm(c) → 4pm(c) → 5pm(c)**. Add 9am or 2pm to practice a larger nested system and threshold bookkeeping.

### Part (d): a dependent reconstruction and consistency check

Every version hides the answer as the constant term of a degree-1 polynomial and defines three evaluations using answers from (a), (b), and one specified subpart of (c). Most use inputs 1, 2, 3; **11am and 12pm use 1, 2, 4**. The selected subpart of (c) also changes, so read the index carefully. Boolean answers become 1 or 0; 11am instead assigns numerical values to A and B.

Any two correct evaluations at distinct inputs determine the line. Compute its slope using a modular inverse and then its constant term. Use the third evaluation to check consistency; disagreement indicates that at least one earlier answer or the interpolation arithmetic needs review. It does not identify which one by itself. Do not assume equally spaced inputs in every version.

Practice: 10am(d) for a non-unit slope, then 11am(d) or 12pm(d) for unevenly spaced inputs. There is no need to perform a fresh quadratic interpolation from all three points: the degree bound is one.

### Quiz 4 wording and answer-key caveats

- **11am Polynomials(b):** The key gives 3 roots from degree bounds of at most 2 and at most 3. This needs the extra assumption that the sum is nonzero. As written, f = 1 and g = −1 fit the respective interpolation degree bounds, but their sum is the zero polynomial and vanishes at every field element. Also, interpolation from a given number of points supplies a degree bound, not necessarily an exact degree.
- **5pm Polynomials(b):** The intended bound d + 3 assumes the interpolated factor is nonzero. If its four outputs are all zero, its interpolant is zero and the product vanishes everywhere. Under a specified finite field, any distinct-root count is also capped by the field size.
- **5pm ECC(a):** The intended answer is a three-point original message, treating five transmitted points as exactly the minimum n + 2 required for one unknown error. Without a minimum-redundancy assumption, sending five only implies n ≤ 3, not a unique original message length.
- **4pm Polynomials(a):** Some explanatory sentences list copied input locations inconsistent with the actual points 1, 3, 4. The displayed basis formulas and final interpolant use the correct inputs; rely on the actual point set when checking them.
- **Repeated homework reference:** The polynomial reduction solutions refer to “HW5 Q4,” but the local Homework 5 currently has tree properties in Problem 4. Treat that as a source cross-reference mismatch; the mathematical warning about x = 0 remains valid.

These caveats distinguish the keys' intended methods from missing assumptions or copied prose. They are not new quiz topics.

---

## Quiz 5 — Graphs

All nine distinct official versions have **five questions**, with a printed pass threshold of **4 of 5**. The format is stable: **(a,b) true/false, (c,d) numerical short answers, and (e) a short proof**. The subject matter rotates across these slots. This official format supersedes the six-question Graphs section suggested in the earlier mock.

| Family | Representative versions / subparts | What changes and what to practice |
|---|---|---|
| Trees and forests | 9am(a,c), 4pm(c), 11am(d), 5pm(d) | Use n − 1 edges per tree and n − k edges for a forest with k components; convert between edge counts and degree sums. |
| Complete graphs | 1pm(a), 2pm(a), 3pm(a), 10am(c), 5pm(c) | Compute n(n − 1)/2 or solve that equation for n. Do not count each undirected edge twice. |
| Hypercubes | 9am(b), 11am(b,c), 10am(d), 12pm(d), 2pm(d), 3pm(b), 4pm(a), 5pm(b) | Distinguish dimension d, vertex count 2ᵈ, degree d, edge count d·2ᵈ⁻¹, and degree sum d·2ᵈ. |
| Eulerian tours | 10am(a), 11am(a), 12pm(a), 4pm(b); several (e) proofs | Check even degree and connectivity of the vertices incident to edges. Complete graphs change behavior with the parity of their vertex count. |
| Connectedness and cycles | 12pm(b), 1pm(b,e) | Connected plus n − 1 edges characterizes a tree; connected plus n edges forces a cycle. |
| Euler's formula | 10am(b), 2pm(b), 5pm(a), 9am(d), 4pm(d) | Rearrange v − e + f = 2 and include the outer face. The prompts supply connectedness and planarity. |
| Edge additions/deletions | 10am(d), 11am(c), 2pm(c), 12pm(c), 1pm(c), 3pm(c) | Distinguish retaining a spanning tree, exceeding a planar bound, and achieving a planar maximum. These are different questions. |
| Graph complements | 1pm(d), 3pm(d), 11am(e), 2pm(e), 4pm(e) | Complement edges total n(n − 1)/2 minus the original edge count; complementary degrees sum to n − 1 at each vertex. |

### The short proof changes method across versions

| Versions, part (e) | Claim / main method |
|---|---|
| 9am, 3pm | A complete graph of odd order with one missing edge has two odd-degree vertices. The 3pm version hides that structure in the counts 9 vertices and 35 edges. |
| 10am | Count leaves in a tree whose degrees are 1 or 3 by introducing a leaf-count variable and applying the degree-sum formula. |
| 11am | Count the complement's edges and violate the simple-planar bound. |
| 12pm | Combine a proposed minimum degree of 6 with the degree-sum formula and planar edge bound to obtain a contradiction. |
| 1pm | Recognize a tree from connectedness and edge count, or use the degree sum to force an odd-degree vertex; conclude no Eulerian tour. |
| 2pm | Use complementary degrees and odd vertex count to transfer even-degree parity; use the separately given connectivity of the complement. |
| 4pm | Subtract a tree's degree sum from the complete graph's degree sum. |
| 5pm | Apply the planar bound separately to each component and add the inequalities. The minimum of three vertices in each component matters. |

Practice: **9am, 11am, and 2pm** provide a useful first set of complete Graphs sections. Then add **10am(e), 12pm(e), 4pm(e), and 5pm(e)** for the other proof methods, and **12pm(c)** for the strict planar-bound threshold. A robust preparation target is to solve the computations quickly and still complete (e), rather than plan to skip the proof.

### Planarity and proof-writing cautions

The 12pm(c) and 3pm(c) questions explicitly ask for nonplanarity **guaranteed by violating the edge bound**. The final edge count must be strictly greater than 3v − 6; equality is not a violation. A particular graph may become nonplanar earlier, but that is not what those questions ask.

In contrast, **1pm(c)** asks for the maximum number of edges that can be added to a seven-vertex tree while keeping it planar. The key's answer, 9, is correct, but its explanation establishes only the upper bound. Staying below the bound does not guarantee planarity for arbitrary added edges. Achievability uses the fact that a simple planar graph on at least three vertices can be extended, by choosing edges appropriately, to a maximal planar graph with 3v − 6 edges. Keep the upper-bound argument separate from an existence argument.

When removing edges to obtain a tree, the intended graph keeps all original vertices. The number to remove is e − (v − 1), and a spanning tree shows that such a choice exists. Arbitrary deletions need not preserve connectedness.

The official versions emphasize undirected counts, parity, complements, and planarity. Directed in/out-degree and walk/path/tour classification from Homework 5 and the mock do **not** appear in these Quiz 5 versions. That narrows the observed pattern, but does not exclude those concepts from the midterm.

---

## Quiz 5 — Graph Induction

Every version has **one proof**, with a printed pass threshold of **1 of 1**. All nine ordinary versions ask different claims; DSP repeats 4pm. The variation is much greater than numerical substitutions: the induction parameter, smaller object, and property that must survive reduction all change.

| Version | Claim | Induction parameter | Essential inductive move |
|---|---|---|---|
| 9am | Every hypercube is bipartite | Dimension | Use the same bipartition in both smaller copies, then reverse the sides in one copy so the joining edges also cross sides. |
| 10am | Every hypercube is connected | Dimension | Handle vertices in the same subcube versus different subcubes; use a joining edge for the latter. |
| 11am | Degree sum over a vertex subset equals twice its internal edges plus its crossing edges | Number of edges | Delete and restore one edge; check whether it has zero, one, or two endpoints in the chosen subset. |
| 12pm | Every red/blue edge coloring of a complete graph has one color connecting every pair by paths | Number of vertices | Remove one vertex. Either it has an edge in the induction hypothesis's connecting color, or all its incident edges have the other color. |
| 1pm | Exactly half the vertices of a hypercube have an even number of ones | Dimension | Prefix 0 preserves parity, while prefix 1 reverses it; count both halves using the hypothesis and its complementary count. |
| 2pm | Every connected graph has a spanning tree | Number of edges | If already acyclic, stop. Otherwise delete an edge on a cycle, justify continued connectivity, and apply the hypothesis. |
| 3pm | A tree with an even number of red vertices can be made all blue by flipping both endpoints of chosen edges | Number of vertices | First make a leaf blue while preserving even parity, then remove it and apply the hypothesis to the remaining tree. |
| 4pm / DSP | Vertices differing in d bit positions have exactly d! shortest hypercube paths | Number of differing positions, not dimension | Partition shortest paths by their first flipped bit; each choice leaves one fewer differing position. |
| 5pm | A ladder with n rungs has 3n − 2 edges | Number of rungs | Remove the last rung's two vertices; restoring them adds exactly three edges. |

### What counts as a complete induction argument

Before writing the algebra, identify **the smaller object and why it satisfies every hypothesis**. For example, arbitrary edge deletion may disconnect a graph, and arbitrary leaf deletion may leave an odd number of red vertices. The 2pm and 3pm constructions deliberately avoid these failures.

State the induction hypothesis broadly enough: the subset identity must cover every graph of the smaller edge count and every vertex subset; the tree-flip claim must cover every smaller tree with the required coloring parity; the shortest-path claim must cover arbitrary endpoint pairs at the smaller distance. Do not hold the vertex count fixed when inducting on edges unless the argument explicitly supports it.

The shortest-path proof must also show that its cases are exhaustive and disjoint: every shortest path flips one currently differing bit first, and paths with different first steps are distinct. Its base case is d = 0, with one empty path. The complete-graph coloring claim uses **one common color for all pairs**; allowing each pair to choose its own color would be a much weaker statement. If including n = 1, add its vacuous base case; the key begins at n = 2.

The 2pm spanning-tree key says that rerouting along the rest of a cycle produces a path. Strictly, that replacement may first produce a walk with repeated vertices. Deleting closed portions yields a simple path, which completes the connectivity justification under Note 10's terminology.

### Practice priorities now that the real quiz is available

Start with **5pm** to establish the induction structure, then **10am and 9am** to practice joining subcubes. Prioritize **11am, 2pm, 3pm, and 4pm** for different induction parameters, preserved hypotheses, and counting cases. Finish with **12pm** for a construction that can change the connecting color. The 1pm parity-count problem is a useful additional check of the two-subcube method.

If time is very limited, a varied five-proof set is **9am, 11am, 2pm, 3pm, and 4pm**. This is a study selection, not a prediction of which proof will reappear.

The earlier HW 5 recommendation can now be refined: **Problem 3** supports the short computations; **Problems 5 and 7(a)** support Eulerian-tour reasoning; **Problem 8(a,b)** supports complements and planar bounds; and **Problems 4(b) and 7(b)** train leaf-removal and recursive-hypercube induction. **Note 10's tree and planar proofs** help with component reasoning and cycle-edge deletion. HW 5 Problem 6 remains valuable proof practice, but its specific connectivity thresholds are not directly repeated in these official versions. Discussion 5 adds direct preparation: Problems 1 and 4 develop the counting facts, Problems 3–4 train recursive hypercubes, Problem 6 compares induction parameters, and Problem 2 diagnoses invalid build-up arguments. The mock’s forest induction is useful supplementary practice, not the actual Graph Induction question in any reviewed version.

---

## Quiz 6 — Countability
All ten versions have **five classification questions**, with a printed pass threshold of **4 of 5**. The blank quiz offers Finite, Countably Infinite, and Uncountably Infinite checkboxes; it does not request five written proofs. The explanations in the keys are useful preparation for recognizing the classification. DSP duplicates 9am, leaving nine distinct versions.

| Family | Versions / subparts | Decisive distinction |
|---|---|---|
| Bounded graph families | 9am(b), 10am(a), 11am(c), 12pm(c), 1pm(b), 2pm(a), 3pm(c), 4pm(b) | A fixed finite vertex set or a bound on the vertex count leaves finitely many possible edge sets under the intended ordinary graph model. Directed edges do not make the family infinite. |
| Paths in a fixed finite tree | 5pm(a) | The prompt forbids repeated vertices and edges, so path length is bounded by the tree's size. Do not replace paths with arbitrary walks. |
| Fixed-degree polynomials | 9am(c), 10am(b), 11am(a), 12pm(b), 1pm(a), 2pm(c), 3pm(a), 4pm(c), 5pm(b) | A finite coefficient field gives finitely many polynomials; rational or prime coefficients give countably many; free real coefficients can give uncountably many even with interpolation constraints. |
| Unrestricted function sets | 9am(d), 10am(e), 11am(d), 12pm(e), 1pm(e), 2pm(d) | A countable domain does not imply countably many functions. Constant functions already inject the real or complex codomain; binary-valued functions on $\mathbb N$ correspond to all subsets of $\mathbb N$. |
| Integer-parameter families and unions | 10am(c), 11am(b), 12pm(a), 1pm(d), 2pm(e), 3pm(b), 4pm(a), 5pm(c) | Finite products/unions of countable sets remain countable. Establish infinitude as well before choosing Countably Infinite. An infinite sequence determined by one integer is different from an arbitrary infinite sequence. |
| CRT solution sets | 9am(e), 10am(d), 11am(e), 12pm(d), 3pm(d), 4pm(e) | All listed systems have pairwise coprime moduli. One solution modulo their product gives infinitely many integer solutions $s+kM$, indexed by $k\in\mathbb Z$. |
| Real-parameter families | 9am(a), 1pm(c), 2pm(b), 3pm(e), 4pm(d), 5pm(e) | Identify an injection from $\mathbb R$ or an uncountable interval; an equation can still leave a free real parameter. |
| A universal modular constraint | 5pm(d) | Requiring $n^2\equiv n\pmod m$ for every positive integer $m$ forces $n(n-1)=0$, leaving only $\{0,1\}$. This is not another infinite CRT progression. |

### The most useful contrasts
The 10am quadratic through two real points has one free nonzero real coefficient, so its family is uncountable. The 2pm and 4pm quadratics through two points over finite fields are finite. Likewise, 3pm and 4pm sequences have an integer parameter and are countably infinite, while 10am(e) allows an independent binary choice at every natural-number input and is uncountable. These contrasts matter more than memorizing the classification of a named object.

For 5pm(d), if $n(n-1)$ were a nonzero integer, the modulus $\lvert n(n-1)\rvert+1$ could not divide it. Thus only 0 and 1 work. This gives a short reason for the answer key's classification without checking infinitely many moduli.

Practice: **9am → 10am → 3pm → 4pm → 5pm** covers the major changes. Add **1pm(d)** for finite unions and compare **10am(b)** with **2pm(c)** for real versus finite-field interpolation. Give yourself a one-sentence justification while practicing, even though the quiz asks only for the classification.

### Quiz 6 wording and answer-key caveats

- **12pm Countability(b):** The question says GF(8), but the key's explanation switches to GF(11) and $11^9$. For formal polynomials of degree at most 8 over the stated eight-element field, the count is $8^9$. The requested classification, Finite, is unchanged; no field arithmetic is needed.
- **11am Countability(b):** The map $a+bi\mapsto(a,b)$ is from the stated set of integer-coordinate complex numbers to $\mathbb Z^2$, not from $\mathbb R$ as the key says. Countably Infinite is still correct.
- **2pm Countability(b):** The prompt uses $3^j$, but the explanation copies $2^j$. The map $j\mapsto3^j$ supplies the intended bijection with the positive reals.
- **Bounded graph questions:** The keys count ordinary edge sets on fixed labels or graph types up to relabeling. Arbitrary external labels or unbounded parallel-edge multiplicities would change the question; those are not the intended model.

---

## Quiz 6 — Computability
Every version asks for **one uncomputability proof**, with a printed pass threshold of **1 of 1**. All nine distinct versions can be solved by using a hypothetical decider for the requested property to solve the Halting Problem. Unlike Graph Induction, the underlying proof method is stable; the wrapper program, observable behavior, and interpretation of the decider's answer change.

| Family | Versions | What the wrapper must do |
|---|---|---|
| Halting on a fixed input | 9am / DSP: a fixed word; 4pm: 67 | Ignore the wrapper's input and simulate the original $P(x)$. The fixed-input halting answer then answers the original arbitrary-input question. |
| Returning a specified kind of value | 11am: a prime on input 0 | Simulate $P(x)$, then return 2. If the simulation never halts, the wrapper never returns a prime. |
| Printing a target string on some input | 12pm, 2pm | Ignore the wrapper's input, suppress the simulated program's output, and print the target only after the simulation halts. |
| Not printing a target string | 10am | Use the same suppressed-output construction, then negate the hypothetical decider's answer. |
| Same returned output on two inputs | 1pm | Return 0 immediately on one distinguished input; on the other, simulate $P(x)$ and then return 0. Nontermination on the second input is not a returned output. |
| Crashing or dividing by zero | 3pm, 5pm | Simulate $P(x)$, then deliberately trigger the requested event. Keep simulated behavior separate from the wrapper's observable event. |

### What a complete reduction must establish
Assume a **total, correct decider** for the target property. Given arbitrary $P$ and $x$, construct the wrapper's code without first executing $P(x)$ to completion; pass that code to the assumed decider. Explain both cases: what happens when $P(x)$ halts and what happens when it runs forever. State how the decider's answer, possibly negated, would decide halting, and conclude that the assumed decider cannot exist.

The direction is **Halting Problem → target problem**: a solution to the target would solve halting. Several keys describe this as “reducing to the Halting Problem,” but their actual constructions reduce the Halting Problem to the target. Follow the construction, not that reversed phrase.

For printing questions, suppression is essential: an arbitrary simulated program might print the target before looping. For crash/division questions, interpret the simulation in the course's halt-or-loop model, or use a step-by-step simulation that keeps simulated errors internal and triggers the wrapper's specified event only after simulated termination. The 3pm prompt calls its crash operation `ThrowError()`; the key uses `crash()`. Use the operation supplied in the prompt.

Practice: **4pm** for the basic fixed-input reduction, **12pm** for output suppression and “some input,” **10am** for negating the answer, **1pm** for an input-dependent wrapper, and **3pm or 5pm** for an execution event. The 9am and 4pm proofs are the same construction with different fixed inputs; 12pm and 2pm change the printed string. Repeating those pairs adds less variety than practicing the 1pm case.

---

## Quiz 7 — Counting
All ten versions have **five questions**, with a printed pass threshold of **4 of 5**. DSP duplicates 2pm. The instructions allow unsimplified factorials, binomial coefficients, and exponents, but forbid summation and product notation ($\Sigma$ and $\Pi$). Ordinary multiplication is allowed.

| Slot                                    | Stable task and variation                                                                                           | Main pitfall                                                                                                                             |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| (a) Product rule                        | Choose one item from each category: quiz problems at 9am-11am, clothing at 12pm-2pm, or bowl ingredients at 3pm-5pm | Multiply the category sizes; do not add them or confuse category choices with ordering the chosen items.                                 |
| (b) Anagrams                            | Divide the factorial of the word length by factorials of repeated-letter multiplicities                             | Count the actual letters first. Multiplicities vary, including three repeated letter groups at 4pm and four copies of one letter at 5pm. |
| (c) Stars and bars                      | Distribute indistinguishable votes, slots, or stars among distinct candidates, runways, or blocks, allowing zero    | For $n$ objects and $k$ recipients, use $\binom{n+k-1}{k-1}$. The stories explicitly remove distinctions that might exist in real life.  |
| (d) Constrained selection or assignment | A different combination of positions, committees, labeled groups, prizes, or complements in each version            | Decide whether order and roles matter and whether repeated choices are allowed before selecting a formula.                               |
| (e) Relative position                   | Nonadjacent pair at 9am-12pm; one person after another at 1pm-4pm; adjacent pair at 5pm                             | Distinguish $n!-2(n-1)!$, $n!/2$, and $2(n-1)!$. “After” means somewhere after, not immediately after.                                   |

### Part (d) carries most of the structural variation

| Version | Construction | Expression |
|---|---|---|
| 9am | Choose exactly two A positions, then fill the other positions from three non-A symbols | $\binom52 3^3$ |
| 10am | Count all four-person committees, then subtract those containing neither designated member | $\binom94-\binom74$ |
| 11am | Assign two volunteers to each of three named stations | $\binom62\binom42$ |
| 12pm | Place the designated pair at the two ends, then permute the middle | $2\cdot5!$ |
| 1pm | Choose the endpoint-bit order and the two middle 1 positions | $2\binom62$ |
| 2pm / DSP | Choose the designated entrant's prize, then fill the other two ordered prize positions | $3\cdot7\cdot6$ |
| 3pm | Choose two technical workshops and one writing workshop | $\binom52\binom31$ |
| 4pm | Choose the shared color, a different third-locker color, then two unrestricted colors | $4\cdot3\cdot4^2$ |
| 5pm | Subtract codes with no zero from all codes | $5^4-4^4$ |

The station labels in 11am distinguish the three groups, so there is no additional division by $3!$. The prize roles in 2pm are ordered, while the committee in 10am has no roles. These are changes in the sample object, not just numerical substitutions.

Practice: complete **9am, 1pm, and 5pm** to cover all three relative-position rules; then work **10am(d), 11am(d), 2pm(d), 3pm(d), and 4pm(d)**. Add **12pm(d)** for fixed endpoints and **4pm(b)** for three repeated-letter groups. Once (a-c) are reliable, spend most extra time on explaining why each constrained count counts every valid object exactly once.

---

## Quiz 7 — Probability Spaces
Every version has **five questions**, with a printed pass threshold of **4 of 5**. The format is stable: (a,b) use simple uniform outcomes or symmetry, (c) asks for an “at least” event suited to a complement, (d) changes the counting model, and (e) uses an unfair die with one distinguished face.

### Complements: the forbidden event changes
Every (c) question rewards identifying the complement before counting, but the complements are not interchangeable.

| Version | Complement to count | Requested probability |
|---|---|---|
| 9am | Neither of two independent integers is divisible by 4 or 5 | $1-(12/20)^2=16/25$ |
| 10am | All three dice show different values | $1-(6\cdot5\cdot4)/6^3=4/9$ |
| 11am | Four coin flips contain no TH transition; all heads precede all tails | $1-5/16=11/16$ |
| 12pm | A five-bit string has no consecutive 1s | $1-13/32=19/32$ |
| 1pm | All three sampled cards are nonprime | $1-\binom63/\binom{10}3=5/6$ |
| 2pm / DSP | A four-digit code has all digits distinct | $1-(10\cdot9\cdot8\cdot7)/10^4=62/125$ |
| 3pm | Both designated books occupy positions 3-6 | $1-(4\cdot3)/(6\cdot5)=3/5$ |
| 4pm | All three sampled balls are nongreen | $1-\binom73/\binom93=7/12$ |
| 5pm | Each die roll differs from the immediately preceding roll | $1-(6\cdot5^3)/6^4=91/216$ |

The 10am and 2pm complements forbid **all repetitions**; the 5pm complement forbids only **adjacent repetitions**. Thus the last uses five choices at every step after the first, even if an earlier nonadjacent value repeats. For 11am, avoiding TH means $H^kT^{4-k}$ for $k=0,1,2,3,4$. For 12pm, the numbers of valid strings with zero, one, two, or three 1s are 1, 5, 6, and 1. Adding probabilities of overlapping adjacent-pair events would double-count.

### Part (d): choose a consistent sample space

| Versions | Family | What must be counted consistently |
|---|---|---|
| 9am, 10am | Positive solutions among uniformly chosen nonnegative integer solutions | For four variables summing to $n$, use $\binom{n-1}3/\binom{n+3}3$, with $n=10$ or 20. Give each variable 1 before counting the numerator. |
| 11am | Two specific people receive president/vice-president roles | Two favorable ordered assignments out of $8\cdot7$; unordered pairs also work if used in both numerator and denominator. |
| 12pm | Three cards all have odd ranks | There are 28 odd-ranked cards, giving $(28\cdot27\cdot26)/(52\cdot51\cdot50)$. |
| 1pm, 2pm / DSP | Exactly two of $d$ independent eight-sided dice show 5 | Choose the two dice and forbid 5 on the rest: $\binom d2 7^{d-2}/8^d$. |
| 3pm | H precedes both I's in a shuffle of FINISHED | Only the relative order of H and the two I's matters; H is first with probability $1/3$. |
| 4pm | Three cards all have distinct colors | The favorable sequential counts are $52,39,26$; the full counts are $52,51,50$. |
| 5pm | Three cards all have distinct ranks | The favorable sequential counts are $52,48,44$; the full counts are $52,51,50$. |

Uniform choice among integer solutions is not the same experiment as independently assigning labeled balls to bins. Likewise, drawing without replacement changes later choices, while independent dice rolls do not. Explain the experiment before choosing a denominator.

### Symmetry and the unfair-die slot
For (a,b), count equally likely outcomes at the correct level. The categories in the election or trivia stories are not themselves equally likely; their member counts determine their probabilities. At 9am(a) and 4pm(a), a fixed position in a uniformly shuffled sequence has the same marginal distribution as the first position. No earlier draws have been observed, so there is no conditioning on their values.

For (e), if an $s$-sided die assigns probability $p$ to one face and gives equal probabilities to all other faces, each ordinary face has probability $q=(1-p)/(s-1)$. In every reviewed version, the requested event includes the special face. If it includes $r$ ordinary faces as well, its probability is $p+rq$. Count the relevant even, odd, prime, square, or multiple-of-three faces; do not assume the whole die is uniform.

Practice: **9am, 11am, 12pm, 1pm, and 5pm** supply varied complete sections. Add **2pm(c)** to contrast arbitrary repetitions with adjacency, **3pm(c,d)** for positions and relative order, and **4pm(d)** to contrast distinct colors with distinct ranks. For the unfair die, one or two examples establish the stable method; additional complement and sample-space variants offer more practice variety.

### Quiz 7 wording and answer-key caveats

- **9am and 10am Probability Spaces(d):** The prompts omit “integer” from “nonnegative solution.” The keys explicitly clarify nonnegative integer solutions; the stars-and-bars ratio uses that intended discrete model.
- **11am and 12pm Probability Spaces(b):** An uncertain historical birthday does not by itself imply equally likely weekdays. The keys assume a uniform distribution over the seven days; state that modeling assumption when using their $5/7$ or $2/7$ answers.
- **3pm Probability Spaces(e):** The explanation initially assigns the special probability $5/21$ to face 9, but the prompt specifies face 2. The later calculation uses face 2 correctly and gives $11/21$ for a prime outcome.

---

## Quiz 8 — Conditional Probability & Bayes
All ten versions have **two questions**, with a printed pass threshold of **2 of 2**. DSP duplicates 12pm. Every version has the same two families, but their order changes: the arrival story is (a) at 10am, 11am, 2pm, and 3pm, and (b) in the other versions.

| Family | What changes | Stable method |
|---|---|---|
| Recover an intersection | Four supplied marginal/conditional probabilities | Use $P(A\cap B)=P(A\mid B)P(B)=P(B\mid A)P(A)$. Either route suffices; the other checks the arithmetic. |
| One person arrives, given at least one arrival | Names, individual arrival probabilities, and which person is requested | Translate the observation into a union; its intersection with the requested person's arrival event is just that arrival event. |

For independent arrival events $A,B$ with probabilities $p,q$, respectively,

$$
P(A\mid A\cup B)=\frac{p}{p+q-pq}.
$$

The denominator can also be obtained by partitioning on $A$: $P(A\cup B)=p+(1-p)q$. Independence justifies $P(A\cap B)=pq$; it does **not** allow dropping the conditioning on $A\cup B$. “At least one” includes both people arriving, so it is different from “exactly one.” If the question requests $B$, use $q$ in the numerator. The requested person is the second named person at 9am, 3pm, and 4pm.

Practice: **9am and 10am** cover both question orders and target-person positions; **4pm(b)** checks the method with a different pair of probabilities. Further versions mainly train arithmetic. Neither family asks for a general Bayes proof, and the observed stories are narrower than the full range of inference problems in Note 17.

---

## Quiz 8 — Independence & the Product Rule
Every version has **four questions**, with a printed pass threshold of **3 of 4**: multiply three given mutually independent event probabilities, compute a specified set of empty bins, and justify two true/false independence decisions with calculations. These families move between (a-d), so practice by task rather than letter.

### Two stable computations
For the triple intersection, mutual independence is explicitly given, so multiply the three marginals. Pairwise independence alone would not justify that step.

For $b$ independent balls, each uniform over $n$ bins, the probability that a **specified set of $k$ bins** is empty is $((n-k)/n)^b$. Multiply across the independent ball throws. Do not multiply probabilities that individual bins are empty: those bin events are generally dependent. There is no $\binom nk$ factor when the prompt already names the bins. Examples include **11am(d)** (one specified bin), **12pm(d)** (five specified bins), and **1pm(a)** (the last three bins).

### The two independence decisions
Every version contains one pair of disjoint, positive-probability events built from two dice. Their intersection has probability zero while the product of their marginals is positive, so they are dependent. The first-die restriction and the sum/product condition vary. Even though the dice are independent, events that use overlapping information from those dice need not be independent.

The other decision supplies the more useful contrasts:

| Version / part | Events | Independent? |
|---|---|---|
| 9am(d), 10am(b) | Perfect square and even on a 4-sided or 6-sided die | Yes: respectively $1/4=(1/2)(1/2)$ and $1/6=(1/3)(1/2)$. |
| 11am(b) | Perfect square and even on a 10-sided die | No: $1/10\ne(3/10)(1/2)$. Changing the die changes the conclusion. |
| 12pm(a) / DSP | At most 4 and prime on an 8-sided die | Yes: $2/8=(4/8)(4/8)$. |
| 1pm(c) | Odd and prime on a 6-sided die | No: $2/6\ne(3/6)(3/6)$. |
| 2pm(d) | Multiple of 3 and multiple of 4 on a 12-sided die | Yes: $1/12=(4/12)(3/12)$. |
| 3pm(a) | Even and multiple of 4 on an 8-sided die | No: the second event is contained in the first, and $2/8\ne(4/8)(2/8)$. |
| 4pm(b) | First of two 4-sided dice is 1; the rolls differ by exactly 2 | Yes: $1/16=(1/4)(4/16)$. Shared information does not automatically imply dependence. |
| 5pm(c) | First of two 4-sided dice is 2; their sum is 4 | No: $1/16\ne(1/4)(3/16)$, even though the events overlap. |

For each decision, identify the equally likely outcomes, calculate $P(A)$, $P(B)$, and $P(A\cap B)$, and compare. The quiz explicitly requests a justification with calculations; the true/false choice alone is insufficient. In general, disjoint events can be independent if one has probability zero, but all disjoint pairs in these questions have positive marginals.

Practice: **9am(d) → 11am(b)** for a changed conclusion with the same event descriptions, then **3pm(a), 4pm(b), and 5pm(c)** for containment and two-die overlaps. Add one disjoint-pair question and the two routine computations to cover the whole section.

---

## Quiz 8 — Inclusion-Exclusion & the Union Bound
Every version has **three questions**, with a printed pass threshold of **2 of 3**. Each includes a two-event union calculation, an exact probability that at least one of three designated bins is empty, and a union-bound problem. Their letter positions change across versions.

### Exact probabilities: two stable families
The two-event calculation always uses $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ with all three quantities supplied. Independence is neither given nor needed.

For the empty-bin question, let $E_i$ mean that designated bin $i$ is empty. With $b$ independent uniform throws into $n$ bins, a specified intersection of $j$ empty-bin events has probability $((n-j)/n)^b$. Thus the probability that at least one of the three designated bins is empty is

$$
3\left(\frac{n-1}{n}\right)^b-3\left(\frac{n-2}{n}\right)^b+\left(\frac{n-3}{n}\right)^b.
$$

| Versions / parts | Designated bins | What changes |
|---|---|---|
| 9am(b), 12pm(c) / DSP, 3pm(b) | First three of four bins | $b=5,9,6$, respectively; all three being empty means every ball lands in the fourth bin. |
| 10am(c), 1pm(a), 4pm(c) | Last three of seven bins | $b=8,6,4$; four bins remain available when all three designated bins are empty. |
| 11am(a), 2pm(b), 5pm(a) | All three bins | $b=7,12,8$; the triple intersection is impossible because at least one ball is thrown. |

The coefficients are 3, 3, and 1 because there are exactly three designated events, regardless of the total number of bins. This is an exact inclusion-exclusion calculation, unlike the upper bounds below.

### Union bounds: choosing the events is the variable skill
Define events whose union is the requested event, calculate the probability of one, count the choices, and sum. The events in the union need not be independent or disjoint.

| Family | Versions / parts | Bound and event choice |
|---|---|---|
| A shared birthday or birth month among a pair | 10am(a), 3pm(c), 4pm(a) | Union over pairs of people: $\binom{24}{2}/365$, $\binom52/12$, and $\binom{25}{2}/365$, respectively. |
| A larger group sharing a birth month | 9am(c), 5pm(b) | Union over six-person or twelve-person subsets: $\binom{24}{6}(1/12)^5$ or $\binom{24}{12}(1/12)^{11}$. |
| At least one empty bin | 11am(b) | Union over five bins: $5(4/5)^{13}$. |
| At least two empty bins | 12pm(b) / DSP | Union over pairs of bins: $\binom92(7/9)^{27}$. |
| At least one bin with exactly two balls | 1pm(c) | Union over seven bins: $7\binom{40}{2}(1/7)^2(6/7)^{38}$. |
| At least one bin with exactly one ball | 2pm(a) | Union over twelve bins: $12\binom{50}{1}(1/12)(11/12)^{49}=50(11/12)^{49}$. |

For $r$ people sharing one of $m$ equally likely dates or months, a fixed group's probability is $m^{-(r-1)}$: the first person's category is unrestricted and the other $r-1$ must match. For exactly $r$ balls in a fixed bin, choose those balls and require **every other ball to avoid the bin**. “At least one bin with exactly $r$ balls” does not mean “at least $r$ balls in a bin.”

The birthday and union-bound occupancy keys use independent samples, although those prompts state uniform sampling without always spelling out independence. State that intended model: uniform marginals alone do not justify the powers. Independence is used to calculate each event's probability, not to apply the union bound itself. A bound greater than 1 remains valid but uninformative; it can be replaced by its minimum with 1.

Practice: **9am, 11am, and 1pm** as complete sections cover all three exact empty-bin settings and three union-bound constructions. Add **12pm(b)** for pairs of empty bins, **10am(a)** for birthday pairs, **2pm(a)** for exactly one ball, and **5pm(b)** for the larger matching group. The main transfer task is deciding what indexes the union, not memorizing the final coefficient.

### Quiz 8 answer-key caveats

- **9am Independence(c):** The zero-intersection explanation says the dice sum is 6; the prompt specifies 9. Use 9. The listed sum-9 outcomes, probability $1/9$, and False conclusion are correct.
- **10am Independence(a):** The sum-4 outcome list ends with $(3,2)$; it should be $(3,1)$. The count of three outcomes and False conclusion are unchanged.
- **2pm Independence(c):** The zero-intersection sentence says “product” where the prompt asks for the sum to be 8. The calculation correctly uses the sole sum-8 outcome $(4,4)$.
- **3pm Independence(b):** The prose says “16 equally likely outcomes,” but two six-sided dice have 36. The displayed probability $3/36=1/12$ and False conclusion are correct.

These are local explanation errors, not changes to the intended methods. Complement bars in the conditional-probability solutions can also disappear during PDF text extraction; the rendered 9am solution correctly partitions on $J$ and $\overline J$.

---

## Quiz 9 — Random Variables & Discrete Distributions

The printed threshold is **3 of 4**. The four questions are (a), (b), (c)(i), and (c)(ii). The cover supplies the named distributions, their probability mass functions, and their means. Answers may be unsimplified, but the cover asks for final expressions without summation or product notation.

| Slot | Variation across the nine distinct versions | How to solve it |
|---|---|---|
| (a) Count values with positive probability | Seven versions count occurrences in independent trials. At 11am and 12pm the draws are cards without replacement. | Include zero. All counts from $0$ through $n$ are possible in these examples. For the card draws, verify that the deck has enough cards of the suit and enough outside it to reach both extremes. |
| (b) Give a distribution | 9am and 12pm take a die roll modulo 3. Other versions use a clipped roll, a square, a coin score, a product, a maximum, a sticker count, or a gap between labels. | List the equally likely elementary outcomes, group them by output value, and give the probability of each group. |
| (c)(i-ii) Name the law and find $P[X=k]$ | 9am, 10am, 11am, 1pm, 2pm, and 4pm stop at the first specified event. 12pm, 3pm, and 5pm count events in a fixed number of trials. | For a geometric wait including the stopping trial, use $(1-p)^{k-1}p$. For a binomial count, use $\binom{n}{k}p^k(1-p)^{n-k}$. In each case, derive $p$ from one trial. |

**Compare 9am(b) with 12pm(b).** Both ask for remainders $0,1,2$. Among eight die faces their multiplicities are $2,3,3$, while among six faces they are $2,2,2$. The transform is identical, but only the second distribution is uniform.

**Compare 1pm(c) with 12pm(c).** At 1pm the game stops on the first *unsuccessful* round. Six of sixteen ordered dice pairs differ by one, so the stopping probability is $10/16=5/8$ and $P[X=3]=(3/8)^2(5/8)$. At 12pm the recipe experiment always runs for 15 dishes. Two of twelve sauce-topping combinations succeed, so the count of unsuccessful dishes is $\mathrm{Binomial}(15,5/6)$.

---

## Quiz 9 — Expectation & Linearity

The printed threshold is **2 of 2**. Part (a) asks for an expected count. Define an indicator for one occurrence, count how many indicators there are, and multiply by the probability of one occurrence when symmetry makes those probabilities equal. Linearity applies even when occurrences overlap.

| What one indicator represents in (a) | Versions | Expected count |
|---|---|---|
| One person or question receives an exact unordered pair | 9am gift recipients, 5pm answer choices | $9/\binom{8}{2}$ and $100/\binom{4}{2}$, respectively. Each has one favorable pair. |
| A run starts at a particular position | 10am skating tricks, 11am typing “7070” | $698(1/7)^3$ and $7067(2/12)^4$. A length-$r$ run has $n-r+1$ possible starts. |
| Two consecutive days match | 1pm BART line, 2pm line and departure time, 3pm lane and stroke | $699/5$, $364/12$, and $364/20$. Given the first day's choice, the next day must repeat it. |
| An unordered pair chosen from the whole group meets a condition | 12pm two people both order stew, 4pm two games have matching songs | $\binom{26}{2}(1/3)^2$ and $\binom{700}{2}/7$. The stew is specified in advance. For the songs, any first choice can be matched. |

Part (b) asks for $E[X+Y]$ in eight versions and $E[3X+Y]$ at 1pm. Compute each mean separately and retain its coefficient. The second variable can depend on the first. At **4pm**, $Y=X\bmod 3$ for a ten-sided die, so $E[Y]=(0\cdot3+1\cdot4+2\cdot3)/10=1$ and $E[X+Y]=6.5$.

Several versions change the outcomes that contribute to $E[Y]$. At **12pm**, multiply survival through day 1 by the conditional burnout probability on day 2. At **3pm**, Bob opens a third box whenever the first two miss, whether or not the third contains gold. At **5pm**, the final roll is known to be doubles, so only six equally likely pairs remain when counting high dice. The other versions use a gap between slips (9am), distinct die faces (10am), a payoff based on a Poisson count (11am), the smaller of two dice (1pm), or even labels in the first two positions of a shuffle (2pm).

---

## Quiz 9 — Joint Distributions & Independence of RVs

The printed threshold is **3 of 4**. Part (a) asks for the distribution of a sum. Parts (b)(i-iii) ask for a missing cell in a $2\times2$ joint table, a marginal probability, and a justified independence decision.

| Sum in (a) | Versions | Reason |
|---|---|---|
| Independent binomials with a shared $p$ | 9am, 11am, 2pm, 4pm | Pool the trials to get $\mathrm{Binomial}(n_1+n_2,p)$. At 4pm one count consists of a single trial. |
| Independent Poissons | 10am, 12pm, 1pm, 3pm, 5pm | Add the parameters to get $\mathrm{Poisson}(\lambda_1+\lambda_2)$. The rates can differ. |

In (b), subtract the three known cells from 1. Every version asks for a row or column whose two entries were already supplied, so (ii) can also serve as an independent arithmetic check. For (iii), compare a joint cell with the product of its row and column totals.

- **Dependent at 10am, 12pm, 2pm, and 4pm.** One failed equality settles the question. At 12pm the $(0,1)$ cell is $1/12$, while $P[X=0]P[Y=1]=(1/4)(1/2)=1/8$.
- **Independent at 9am, 11am, 1pm (also DSP), 3pm, and 5pm.** At 1pm the $(1,1)$ cell equals $(1/3)(1/4)=1/12$. To complete the proof, check the other three cells or explain why they follow. Since both variables are binary, taking complements of $X=1$ and $Y=1$ gives every remaining pair. This last step is what makes a single matching cell sufficient here.

---

## How quizzes draw from notes, homework, and discussions

Added October 21, 2026; extended November 12 for Quizzes 6-7, November 19 for Quiz 8, and November 24 for Quiz 9. This comparison uses the official Quiz 0-9 questions and solutions, the corresponding course and lecture notes, the HW00-HW10 solution PDFs, and Discussion 0-7, 9, and 10 solution PDFs in Inbox. Discussion 5’s blank worksheet was also checked against its solution document. The homework PDFs include problems missing from the partial local homework notes, particularly HW00, HW01, and HW03. The earlier topic-by-topic analysis remains the reference for variation within each quiz.

**Yes: there are strong, specific connections to notes, homework, and discussions.** The recurring pattern is to assess a small set of topic skills through familiar computations, shortened exercises, and proofs that transfer a familiar argument to a different claim. The discussions materially strengthen this conclusion: Discussion 4 explicitly teaches the layered secret-sharing constructions that the homework-only comparison could identify only as extensions. Some questions repeat a worked example with the same numbers; others change the mathematical structure enough that memorizing the homework solution will not suffice. Similarity establishes a useful study relationship, but usually cannot establish whether a question was taken directly from homework, discussion, a note, or a shared source.

### What the course itself says

The saved Fall 2026 course policies, pp. 1–3, describe a progression from lecture to homework to discussion to quiz, and say assessments draw on a mix of those sources. HW00 solutions, Problem 1(b)(iv), say Friday quizzes cover the previous week's topics. This supports matching a quiz to its **topic block**, rather than to whatever was most recently mentioned in lecture. Quizzes 1-7 have two topic sections each; Quiz 0 has one, and Quizzes 8 and 9 each have three.

The Lecture 3 notes, under “Quiz Logistics and Expectations,” record more specific guidance: regular homework problems calibrate quiz difficulty, while the harder problems at the end and the stretch problems develop skills beyond the expected quiz difficulty. They also record that Quiz 0 requires direct proof even though other techniques had already been introduced. These lecture notes are a record of the instruction; the official quiz prompts independently confirm the direct-proof requirement.

### Topic map: which material is closest to each quiz?

The topic blocks line up closely: Quiz 0 with HW00 and Discussion 0, continuing through Quiz 5 with HW05 and Discussion 5. After the stable-matching block, **Quiz 6 corresponds to HW07 and Discussion 7, Quiz 7 to HW08 and Notes 15-16, and Quiz 8 to HW09, Discussion 9, and Notes 17-18**. Quiz 9 aligns with HW10, Discussion 10, and Notes 19-20. Quiz and homework numbering no longer match. This is an observed content correspondence, not a rule that every exercise appears on its quiz. Discussion 6 breaks a simple one-topic numbering interpretation: it includes stable matching and review of several earlier topics.

| Quiz | Notes, homework, and discussions to compare | What carries into the quiz |
|---|---|---|
| 0: Direct proofs | N0 N1 Sets, Mathematical Notation, and Direct Proof; HW00 solutions, Problems 4–5; Discussion 0 solutions, Problems 1–3 | Replace parity/divisibility assumptions with integer witnesses, then factor into the required form. The quiz removes the homework's assumption/goal scaffolding and changes the expressions and target divisors. |
| 1: Logic and proof techniques | N2 Propositional Logic, Quantifiers, and Negation; N3 Proof Techniques; HW01 solutions, Problems 1–4 and 6; Discussion 1 solutions, Problems 1–2 and 4–5 | Translation, truth tables, negation, quantified equivalence, choosing a proof method, and deciding whether a claim needs proof or a counterexample. The quiz samples these skills with shorter formulas and different claims. |
| 2: Induction and modular arithmetic | N4 Mathematical Induction; N5 Modular Arithmetic; HW02 solutions, Problems 1–3 and 5; Discussion 2 solutions, Problems 1–5 | Inequality induction, recurrence reasoning, modular powers, inverses, linear congruences, and proofs from the definition of congruence. The induction section ranges beyond the specific homework claims. |
| 3: CRT and RSA | N6 Euclid's Algorithm, Unique Factorization, and Modular Arithmetic; N7 Public Key Cryptography; HW03 solutions, Problems 1–6; Discussion 3 solutions, Problems 1 and 3–6 | Three-congruence CRT, extended Euclid, key/encryption setup, private-exponent computation, and reasoning about modified RSA. |
| 4: Polynomials, secret sharing, and ECCs | N8 Polynomials, Finite Fields, and Secret Sharing; N9 Error-Correcting Codes; HW04 solutions, Problems 1–6; Discussion 4 solutions, Problems 1 and 3–6 | Quadratic interpolation, degree/root bounds, equivalent polynomial functions, weighted and layered sharing, error-locator degrees, and recovery thresholds. This is the clearest example of compact quiz slots corresponding to exercises across both homework and discussion. |
| 5: Graphs and graph induction | N10 Graphs; HW05 solutions, Problems 3–8; Discussion 5 solutions, Problems 1–6 | Graph counts, Eulerian-tour conditions, complements and planarity, plus leaf removal, two-subcube constructions, and cycle-edge deletion. The induction claims are generally different from the homework claims. |
| 6: Countability and computability | N12 Countability and Infinity; N13 Self-Reference and Computability; HW07 solutions, Problems 1-5; Discussion 7 solutions, Problems 1-5 | Classify sets using finite products, encodings, injections, and infinite choices; turn a hypothetical property decider into a halting decider with a wrapper program. |
| 7: Counting and probability spaces | N15 Counting; N16 Introduction to Discrete Probability; HW08 solutions, Problems 1-5 | Product/combinations rules, repeated-letter permutations, stars and bars, uniform and nonuniform probabilities, complements, and positional constraints. HW08's more involved Minesweeper and parking questions combine these methods more extensively. |
| 8: Conditional probability, independence, and combinations of events | N17 Conditional Probability and Bayes' Rule; N18 Inclusion-Exclusion and Combinations of Events; HW09 solutions, Problems 1-5; Discussion 9 solutions, Problems 1-2 and 4 | Conditional/intersection identities, Bayes with a union as evidence, independence checks, fixed empty-bin probabilities, inclusion-exclusion, and union bounds over bins or groups of people. |
| 9: Random variables, expectation, and joint distributions | N19 Random Variables - Distribution and Expectation, N20 Random Variables II - Linearity of Expectation, HW10 solutions, Problems 1-4, and Discussion 10 solutions, Problems 1-4 | Support and probability mass, geometric waits, indicators, sums of independent binomials or Poissons, and independence from a joint table. |

### Concrete matches and how the questions are transformed

#### An actual repeated worked example: RSA

Note 7's RSA example and **HW03 Problem 4(b–d)** use $p=5$, $q=11$, and $e=3$, giving $N=55$ and the course's standard inverse $d=27$. Quiz 3, 9am, RSA(a,b), asks for the public key, encryption function, and private exponent with exactly these parameters, merely swapping the names of the two primes. This is a direct numerical match across notes, homework, and quiz. Other versions retain those question roles but change the primes and exponents. Because the example exists in both sources, it does not establish that homework alone supplied it.

CRT shows the more common transformation. **HW03 Problem 1** walks through the inverse construction in six subparts; **Problem 3** gives a three-counter story that becomes three congruences. The quiz supplies three congruences directly and asks for the smallest natural solution. It removes the story and intermediate prompts while retaining the construction and final normalization.

#### The same logical obstacle with less surrounding work

**HW01 Problem 3(c)** becomes, after negation and implication rewrites, a comparison between one witness satisfying both predicates and separate witnesses satisfying them individually. Quiz 1, 1pm, Logic(f), tests that obstacle directly: $\exists x(P(x)\land Q(x))$ versus $(\exists xP(x))\land(\exists xQ(x))$. The quiz isolates the decisive step of a longer homework problem.

**HW01 Problem 4(a)** asks whether $a+b\le15$ implies $a\le11$ or $b\le4$, guiding the student toward contraposition. Quiz 1, 10am, Proof Techniques(a), changes this to $x-y<2z\implies x<z$ or $y>-z$. The transferable move is to negate the disjunction into two simultaneous inequalities. The quiz no longer asks which method to use before requesting the proof.

Likewise, **HW02 Problem 2(b)** counts invertible residues modulo 10; Quiz 2's 11am, 12pm, and 1pm Modular Arithmetic(e) ask the same kind of question modulo 14, 15, and 16. **HW02 Problem 3(b)** proves compatibility with addition and multiplication; the 12pm and 1pm quiz versions ask special cases with a common multiplier or summand. These are close adaptations, not just shared topic labels.

#### A homework procedure becomes a compact quiz slot

**HW04 Problem 3** constructs all three Lagrange basis polynomials over $\mathrm{GF}(7)$ at inputs 1, 2, and 3, then combines them. Quiz 4, 9am, Polynomials(a), uses the same field and input locations, changes the outputs, and supplies the same $\Delta_2(x)=6x^2+4x+4$. One output is zero, so only one additional nonzero-weight basis term needs to be constructed. Across the versions, this preserves interpolation while shortening the arithmetic.

The other polynomial slots track **HW04 Problem 2** (degree and root reasoning) and **Problem 5** (equivalent polynomials using FLT). In particular, Problem 5(a)'s warning that $x^{p-1}$ and 1 differ at zero is exactly the trap behind the quiz's exponent-reduction questions. **The matching local exercise is HW04 Problem 5, despite the quiz keys' “HW5 Q4” reference.** The new homework solutions resolve where that material actually appears without resolving why the printed reference is wrong.

For ECCs, **HW04 Problem 4(a)** asks for the degree of $Q=PE$ before setting up and checking a decoding system. Quiz 4, 10am, Secret Sharing & ECCs(b), isolates that degree calculation with different values. Other versions ask whether recovery is guaranteed or how many packets are needed; they do not require the full numerical decoding performed in **HW04 Problems 4 and 6**. Note 9 and Lecture 9 explain why known error locations cost less redundancy than unknown ones, which is essential when the quiz changes that condition.

#### Homework teaches a construction; the quiz changes its requirements

**HW04 Problem 1** introduces weighted secret sharing: give two distinct shares to each TA and one to each reader on a degree-2 polynomial. Quiz 4's 10am president/officers problem uses the same weighting principle for “president plus one officer, or three officers.” But the 9am and 3pm versions require several groups to authorize jointly, and 4pm offers alternative authorization routes. **Discussion 4 Problem 6 supplies the missing bridge:** its United Nations problem teaches weighted shares, alternative authorization routes, and sharing a group’s share among its members. These are explicit preparation for the quiz’s layered designs, as detailed below. One memorized allocation still does not solve every version; the quiz changes thresholds and how the groups combine.

The graph questions behave similarly. **HW05 Problem 8(a,b)** combines complement edge counts with the planar bound. Quiz 5, 11am, Graphs(e), turns that into a specific 10-vertex, 11-edge example: its complement has $45-11=34$ edges, exceeding $3(10)-6=24$. The general argument becomes a short numerical proof.

For induction, **HW05 Problem 4(b)** removes a leaf to prove that a tree is bipartite. Quiz 5's 3pm tree-color-flipping problem also suggests a leaf, but now the reduction must preserve an even number of red vertices. **HW05 Problem 7(b)** constructs a Hamiltonian cycle from two smaller hypercubes; the 9am, 10am, and 1pm quiz proofs use the same recursive object for bipartiteness, connectivity, or parity counts. **Note 10's proof of Euler's formula** deletes a cycle edge while preserving connectivity; the 2pm spanning-tree proof reuses that reduction for a different conclusion. In each case, learn why the reduction is valid, then check which new invariant the quiz requires.

#### Quiz 6: the reduction template is explicit preparation
**Note 13's Easy Halting Problem** fixes the tested input at 0 while a wrapper ignores that input and runs the original program on its original input. Quiz 6 9am and 4pm use that same construction with a different fixed input. **HW07 Problem 2** scaffolds the construction that runs $P(x)$ and then returns TRUE; Quiz 6 11am changes the observable result to returning a prime, while 12pm and 2pm change it to printing a string. **HW07 Problem 5(a)** also uses a specified return value; **Discussion 7 Problems 4 and 5(a)** explicitly teach the wrapper template and suppression of print statements. The quiz removes the intermediate prompts and requires the complete contradiction argument.

For countability, **HW07 Problem 4** uses the same finite/countably infinite/uncountably infinite classification task. **Discussion 7 Problem 2** distinguishes finite products of countable sets from infinitely many independent binary choices. That directly supports the contrast between fixed-degree rational-coefficient polynomials and all binary-valued functions on the naturals. Discussion 7 Problem 3's monotonic-function proofs are broader than the classifications asked on this quiz.

#### Quiz 7: short counting steps become probabilities
**HW08 Problem 3(a)** counts all four-digit PINs and those with distinct digits. Quiz 7 2pm Probability Spaces(c) uses those same counts, $10^4$ and $10\cdot9\cdot8\cdot7$, and asks for the complementary probability of a repetition. **HW08 Problem 3(e)** counts anagrams of HALLOWEEN; every Counting(b) changes the word while keeping the multiplicity correction. **HW08 Problems 1(c), 3(c), and 3(g,h)** develop stars and bars, which becomes Counting(c) and the positive-solution probability in 9am/10am Probability Spaces(d).

**HW08 Problem 2(e,f)** assigns one outcome a special probability, distributes the remaining probability equally, and then computes an event probability. Every Quiz 7 Probability Spaces(e) repeats this reasoning with an unfair die. **HW08 Problem 3(d)** chooses exactly four head positions; 1pm/2pm Probability Spaces(d) chooses exactly two target dice and adds seven allowed values for every other die. **HW08 Problem 5(a)** counts adjacent cars, the same block-counting structure used directly or by complement in Counting(e). These are concrete method matches; they do not prove which source the quiz author used.

### What the discussions add to the comparison

#### Modular arithmetic and CRT: the same decisive step

**Discussion 2 Problem 1(c)** changes $2y\equiv8\pmod{20}$ into $y\equiv4\pmod{10}$. Quiz 2, 9am, Modular Arithmetic(d), asks students to prove $2x\equiv10\pmod{32}\implies x\equiv5\pmod{16}$. Both require canceling in an integer equation and changing the modulus. The discussion embeds that step in a story; the quiz asks for the justification directly. Discussion 2 Problems 1(a,b) and 2 also distinguish impossible congruences, invertible coefficients, and uniqueness modulo the modulus, closely supporting the quiz’s existence and inverse questions.

**Discussion 3 Problem 1(a)** translates a story into residues modulo 3, 5, and 11 and asks for the smallest solution. Quiz 3, 12pm, CRT, uses those same three moduli with different residues and no story. **Problem 3** explicitly debugs CRT basis terms by testing their residues. That is useful preparation for checking the quiz’s final answer, although the quiz does not itself ask students to debug a supplied solution. Discussion 3 Problems 5–6 practice RSA attacks under changed information or assumptions; they support the conceptual slot, but are not literal copies of the quiz’s exponent and public-information modifications.

#### Discussion 4 closely mirrors the polynomial and ECC slots

**Discussion 4 Problem 3** builds Lagrange basis polynomials one at a time and then combines them. Quiz 4 Polynomials(a) compresses that workflow, supplies one basis term, and changes the field or points. **Problem 1(a–d)** separately checks nonzero-polynomial root bounds, uniqueness from points, and reduction to degree at most $p-1$. These line up with Polynomials(b,c), which turn the general facts into calculations. The discussion’s explicit nonzero condition also reinforces the caveats about zero polynomials in the quiz keys.

**Discussion 4 Problem 4(a–h)** breaks Berlekamp–Welch into message degree, transmission length, error-locator meaning, degrees of $E$ and $Q$, coefficient counts, equations, and recovery. Quiz 4 ECC(a,b) samples short pieces of this workflow. For example, 11am(b) asks only for the degree of $E$ despite displaying received packets. Discussion 4 Problem 5 then performs a numerical decoding example; that full calculation is broader than what the quiz’s ECC slots demand.

#### Secret sharing: more than a general topic match

**Discussion 4 Problem 6(a)** allows either all 193 countries or the Secretary-General plus 55 countries. Its weighted solution gives one point to each country and 138 to the Secretary-General on a polynomial of degree at most 192. Quiz 4 11am(c) preserves this structure at a smaller scale: all four friends, or their leader plus one friend, using degree at most 3 and weights 1 and 3. The names and thresholds change; the authorization logic is the same.

The discussion’s alternative solution separately shares the same secret for two authorization routes and nests the “Secretary-General AND enough countries” route. That closely anticipates Quiz 4 4pm(c): three archivists **OR** a supervisor with two technicians. **Problem 6(b)** goes further by sharing each country’s share among its 12 delegates. Quiz 4 9am(c) uses this same layering idea for all five stations, each requiring three of five crew members. These are concrete construction matches, not merely evidence that secret sharing was covered. The quiz still requires adapting degrees, share counts, and coalition checks to its particular access rule.

#### Graphs: discussion trains both the facts and the reductions

**Discussion 5 Problem 1(a–f)** develops tree/forest counts, the cycle consequence of having at least as many edges as vertices, and planar bounds. **Problem 4** proves complete-graph and hypercube edge counts. Those results become quick decisions or computations in Quiz 5 Graphs. **Problems 3(b) and 4(b)** use two smaller hypercubes, the same decomposition that the quiz applies to different claims such as connectivity and bipartiteness.

**Discussion 5 Problem 6** proves the same odd-degree-vertex theorem directly, by induction on edges, and by induction on vertices. Its edge-removal proof changes only the two endpoint parities; Quiz 5 11am Graph Induction instead tracks whether a removed edge has zero, one, or two endpoints in a chosen subset. The claim changes, but the local accounting method transfers. **Problem 2**, “Build-Up Error?”, explains why constructing some larger graphs does not prove a claim about every larger graph. This directly supports the quiz-writing advice to start with an arbitrary object and justify that its reduction satisfies the induction hypothesis.

For Discussions 0–1, the evidence is mostly shared methods: parity/divisibility witnesses, translation, quantifier order, contraposition, and cases. Discussion 2 Problem 5 adds strong induction on a splitting game, but its invariant-score claim is different from Quiz 2’s winning-strategy games. These weaker matches should not be described as repeated quiz questions.

#### Quiz 8: homework formulas become short calculations and event-selection tasks

**HW09 Problem 1** develops conditional probability, Bayes, total probability, two-event inclusion-exclusion, and the distinction between independence and mutual exclusivity in one dice experiment. Quiz 8 separates those skills into short questions. Its **9am Inclusion-Exclusion(a)** even uses the same values as HW09 Problem 1(b)(ii): $P(A)=1/3$, $P(B)=1/2$, and $P(A\cap B)=1/6$, giving $2/3$. The quiz supplies the probabilities directly instead of first deriving them from dice. This is a numerical match, not evidence of an exclusive source.

**HW09 Problem 5(a-c)** supplies exactly the fixed-empty-bin method used in every Quiz 8 Independence section: $((n-k)/n)^b$. **Problem 5(d)** gives the bound $\binom nk((n-k)/n)^b$ for at least $k$ empty bins. Quiz 8 **11am Inclusion-Exclusion(b)** instantiates it with $(n,k,b)=(5,1,13)$; **12pm(b)** uses $(9,2,27)$. The quiz's exact three-bin union calculation combines those intersection probabilities with Note 18's inclusion-exclusion formula. HW09 Problem 5(e-g) also explains why independent throws do not make empty-bin events independent.

**Discussion 9 Problem 1** practices conditional probability, Bayes, unions, total probability, and an independence calculation in a movie archive. **Problem 2** tests dice-event independence and distinguishes pairwise from mutual independence. These support the quiz's definitions and calculations, while covering conceptual distinctions that the quiz's supplied-mutual-independence multiplication does not itself test.

**Discussion 9 Problem 4(a)** counts exactly $k$ balls in a fixed bin, and **4(c)** unions an occupancy event over all bins. Quiz 8 **1pm Inclusion-Exclusion(c)** and **2pm(a)** combine those moves for exactly two or one ball. Discussion 9 Problem 4(c)'s occupancy threshold is different, so this is a transferred construction rather than a repeated problem. Birth-month questions use the same union-bound reasoning with subsets of people as the indices. For preparation, prioritize **HW09 Problems 1 and 5, then Discussion 9 Problems 2 and 4(a-d)**; HW09 Problems 2-3 and Note 17 broaden Bayes practice beyond the quiz's single arrival-story template.

#### Quiz 9 — From worked exercises to quiz questions

**HW10 Problems 1-3** develop the three quiz topics in order. Problem 1(d-e) takes a five-flip count from its support through its mass function to its name. The quiz tests those steps on separate experiments. Problem 2(g-h) supplies the hint to use indicators for odd die rolls. Quiz 9 Expectation(a) leaves the choice of indicator to the student. Problem 3(c-f) builds a joint table and derives marginals before testing independence. The quiz supplies three cells and asks for the remaining deductions.

**Discussion 10 Problem 4(b)** asks how often “book” appears in a million keystrokes. Quiz 9 **11am Expectation(a)** changes the target to “7070”, gives two keys to each target digit, and allows overlapping occurrences. The same starting-position argument gives $7067(2/12)^4$. **Discussion 10 Problems 1(e) and 3(b)(iii)** give the two sum laws used in Joint Distributions(a) across the bank. **Problem 2(a-b)** supplies the first-success derivation used in six Discrete Distributions versions.

### The recurring construction pattern

Across these ten quizzes, the most defensible inference is that **each topic has a small assessment template, with different amounts of variation inside its slots**. Logic repeatedly separates translation, evaluation, classification, and equivalence. RSA separates setup, inverse computation, and a conceptual modification. Polynomials separates interpolation, degree reasoning, and equivalent functions. Graphs separates two true/false decisions, two computations, and a short proof. Countability separates classification from the single Computability proof. Counting and Probability Spaces each use five recurring slots, with the greatest transfer demands concentrated in a few of them. Quiz 8 preserves its question families while changing their letter positions; its union-bound question varies which events must be counted. Quiz 9 fixes the letter positions but changes the event being counted and the outcomes grouped under each random-variable value. These divisions correspond closely to skills developed separately in the notes, regular homework, and discussions. Discussion sheets often isolate those skills in warm-ups before combining them in longer problems; the quiz selects a few steps and removes much of the scaffolding.

The variations then occur at three levels: change the numbers or story; change a condition that determines whether a theorem applies; or change the claim while preserving a useful proof technique. CRT is mostly the first. Quantifier scope, inverse existence, the zero-input FLT exception, error locations, and planarity hypotheses illustrate the second. Induction and graph induction rely heavily on the third. The stable format therefore predicts **what kind of work to practice** more reliably than it predicts the next statement to prove.

The notes contribute more than definitions to memorize. Their proof steps supply reusable arguments, and their hypotheses supply the distinctions tested by short conceptual questions. The quiz instructions allow established results from notes or lecture unless otherwise stated, but a statement explicitly assigned for proof still needs to be proved. Earlier material also remains active: extended Euclid supports RSA, FLT supports polynomial reduction, and ordinary induction becomes graph induction. Topic sections are not mathematically isolated.

Homework is usually broader and more scaffolded than the quiz, but “quiz = easier homework with new numbers” is too strong. Quiz 2's games require a winning strategy and a decreasing measure. HW02 Problem 1’s factorial inequality and Discussion 2 Problem 5’s split-stack score invariant provide induction practice, but neither supplies those strategies unchanged. Quiz 4's final secret-recovery part deliberately depends on earlier answers, whereas Quiz 3 explicitly says its RSA subparts can be done independently. Even the relationship among subparts is something the quiz can change.

### Limits of the pattern and how to study from it

HW06 concerns stable matching, which still has no official quiz in this bank. The earlier gap for countability and computability is now resolved by **Quiz 6**, supported by HW07 and Discussion 7. **Quiz 7** supplies the first reviewed counting/probability format, supported by HW08 and Notes 15-16; **Quiz 8** extends it to conditioning, independence, and combinations of events, supported by HW09, Discussion 9, and Notes 17-18. Quiz 9 builds on those event calculations with distributions and expectations, supported by HW10, Discussion 10, and Notes 19-20. No Discussion 8 document was located in the reviewed local materials, so the Quiz 7 comparison does not attribute any question to it. Overlap across notes, homework, and discussion still prevents assigning exclusive source percentages or proving which source an author used.

**Discussion 6 is stable-matching and earlier-topic review; it is not the preparation sheet for official Quiz 6's topics.** Problem 1 modifies propose-and-reject; Problem 2 combines an exceeded error budget with partial knowledge of error locations; Problems 3-6 revisit strong induction, CRT, planar/Eulerian arguments, and an interval-graph application. Discussion 7 provides the direct countability/computability connection instead.

The added homework also reinforces the need to reason beyond answer keys. **HW03 Problem 5** proves RSA correctness using $ed\equiv1\pmod{\operatorname{lcm}(p-1,q-1)}$. For the already flagged Quiz 3 11am(c), $3\cdot47=141\equiv1\pmod{20}$, so the homework itself supports correctness even though the quiz key rejects it using modulus 40. This strengthens the existing caveat rather than creating a new quiz pattern.

For preparation, use the corresponding regular homework to build the method, then use the notes to explain its assumptions and the proof steps that justify it. Use discussion warm-ups to check individual steps, then solve the construction or proof problems before attempting a quiz version without intermediate prompts. In particular, prioritize Discussion 2 Problems 1–2 for cancellation and inverses, Discussion 4 Problems 4 and 6 for ECCs and layered sharing, and Discussion 5 Problems 2–6 for graph proof methods. Finally, deliberately change one condition: shared versus separate quantifier witnesses, unique versus multiple congruence solutions, known versus unknown error locations, or a smaller graph that may lose a required property. For induction, practice several different claims and identify the parameter, smaller object, and preserved hypotheses each time. Stretch problems remain useful for depth, but the observed core is fluency with regular exercises plus the ability to adapt their reasoning.

---

## How to use the bank for assessment preparation
The study method applies across the bank. The pass/re-attempt and synthesis rules cited here come specifically from the saved Midterm 1 logistics; check the relevant assessment instructions before applying them to later topics.

1. Prioritize topics you still need to pass. The local logistics say there is no benefit to re-attempting an already-passed topic.
2. Study by family first. Select one representative of each method above, solve it without the answer key, and identify why the method applies.
3. Then test transfer with another version. If only constants change, aim for accuracy and speed. If the proof structure changes, explain your new hypothesis or strategy before writing the proof.
4. Time complete topic sections at approximately 15 minutes, as the logistics recommend. Track errors as method choice, missing justification, theorem-condition error, or arithmetic error.
5. Reserve separate synthesis practice. The official bank reviewed here now covers Quizzes 0-9, through random variables, linearity of expectation, joint distributions, and independence of random variables. Stable Matching still has no official quiz version in the reviewed bank. Use the official versions as the format reference; the Markdown mocks are supplementary practice. The bank also does not provide the midterm’s full synthesis preparation. Discussion 6 includes stable matching and review/synthesis exercises across earlier topics; use it alongside the synthesis bank named in the logistics.

Suggested allocation by variation, within the topics you still need: devote the most breadth of practice to induction, graph induction, and proof techniques; cover modular-arithmetic subtypes and logic quantifier traps; practice several RSA conceptual modifications; cover weighted, nested, and alternative-route secret-sharing designs plus ECC error-location distinctions; master all three polynomial slots because that section requires 3 of 3; cover Graphs short-proof families as well as quick computations; use fewer representative direct-proof and CRT versions once the method is stable. For Quiz 6, prioritize countability contrasts and the complemented, printing, and two-input reductions. For Quiz 7, establish the routine counting slots, then emphasize constrained assignments, complements, and sample-space consistency.

For Quiz 8, first make both conditional-probability families reliable because the threshold is 2 of 2. Then practice the independence contrasts and distinguish three empty-bin tasks: a specified set is empty, at least one of three designated bins is empty, and at least $k$ of all bins are empty. Spend extra time on choosing the events for each union-bound family.

For Quiz 9, start with **11am and 12pm**. Together they cover overlapping starts and unordered pairs, geometric waits and binomial counts, both sum laws, and both independence verdicts. Add **1pm Expectation(b)** for a coefficient on a mean, **3pm Expectation(b)** for a capped wait, and **4pm Expectation(a)** to compare matching any song with 12pm's two orders of a specified dish.
