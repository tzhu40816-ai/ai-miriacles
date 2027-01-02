<!-- 本文件由 scripts/build-docs.mjs 从 data/events.json 自动生成，请勿手工修改。 / Auto-generated from data/events.json; do not edit by hand. -->

# Mathematics: problems AI has solved

183 entries · [← Back to README](../../README.md)

#### 1956｜Given the axioms of logic, can a machine find proofs of theorems by itself?

Newell, Simon and Shaw's program proved 38 of the first 52 theorems in Chapter 2 of Principia Mathematica, one of them more elegantly than the book.

*Logic Theorist*　Sources：[Wikipedia](https://en.wikipedia.org/wiki/Logic_Theorist) (Reference)

#### 1958｜Can a machine prove every propositional theorem in Principia Mathematica?

Hao Wang's program on the IBM 704 proved all 350+ propositional-logic theorems of Principia Mathematica in minutes.

*Hao Wang's IBM 704 program*　Sources：[IBM J. Res. Dev. 1960](https://doi.org/10.1147/rd.41.0002) (Paper)

#### 1959｜Can a machine prove plane-geometry theorems?

Gelernter's geometry prover at IBM used the diagram as a heuristic to prune search and proved high-school-level geometry theorems.

*Geometry Theorem Machine*　Sources：[Wikipedia](https://en.wikipedia.org/wiki/Herbert_Gelernter) (Reference)

#### 1961｜Can a machine solve the integrals on a college calculus exam?

James Slagle's SAINT used heuristic search for symbolic integration and solved 52 of 54 problems from MIT freshman calculus finals.

*SAINT*　Sources：[Wikipedia](https://en.wikipedia.org/wiki/James_Robert_Slagle) (Reference)

#### 1965｜Is there a simple, general inference rule that suits machine execution?

J. A. Robinson's resolution principle let computers carry out complete mechanical reasoning in first-order logic with a single rule, and became the basis of automated theorem proving and logic programming.

*Resolution principle (J. A. Robinson)*　Sources：[JACM 1965](https://doi.org/10.1145/321250.321253) (Paper) · [Wikipedia](https://en.wikipedia.org/wiki/Resolution_(logic)) (Reference)

#### 1976｜Can a machine invent mathematical concepts and conjectures on its own?

Douglas Lenat's AM started from set theory and, guided by heuristics, 'discovered' natural numbers and primes and re-proposed known conjectures such as Goldbach's.

> **Limits：** Rediscoveries, not new mathematics.

*AM (Automated Mathematician)*　Sources：[Wikipedia](https://en.wikipedia.org/wiki/Automated_Mathematician) (Reference)

#### 1976｜Can every map be coloured with four colours so that neighbouring regions differ? (the Four Colour Theorem)

Appel and Haken reduced the proof to about 1,900 configurations checked by computer — the first time a computer was indispensable in proving a famous theorem.

> **Limits：** Computer-assisted exhaustive checking, not a learning or reasoning system; included because it began the long debate over whether machine proofs count as proofs.

*Appel–Haken computer-assisted proof*　Sources：[Wikipedia](https://en.wikipedia.org/wiki/Four_color_theorem) (Reference)

#### 1977｜Can proving geometry theorems be turned into algebra a computer can carry out?

Wu Wen-Tsun's method converts elementary-geometry theorems into computations on polynomial systems, letting computers mechanically prove large classes of geometry theorems.

> **Limits：** Symbolic computation and automated reasoning, not learning-based AI.

*Wu's method (吴文俊)*　Sources：[Wikipedia](https://en.wikipedia.org/wiki/Wu%27s_method_of_characteristic_set) (Reference)

#### 1996-10｜Is every Robbins algebra Boolean? (the 60-year-old Robbins conjecture)

William McCune's automated reasoning program EQP at Argonne found the key proof, settling — together with earlier results — a problem that had resisted mathematicians for decades.

*EQP*　Sources：[Wikipedia](https://en.wikipedia.org/wiki/Robbins_algebra) (Reference) · [William McCune’s original account and proof](https://www.cs.unm.edu/~mccune/papers/robbins/) (Official)

#### 2014-02｜Erdős discrepancy conjecture: must every infinite ±1 sequence have unbounded discrepancy? Start with the case C = 2

Konev and Lisitsa used a SAT solver to prove that no ±1 sequence of length 1161 has discrepancy 2 (one of length 1160 exists), settling the case C = 2; the machine-generated proof certificate is about 13 GB.

> **Limits：** Only the case C = 2; automated reasoning, not learning-based AI.

*SAT solver (Glucose)*　Sources：[arXiv](https://arxiv.org/abs/1402.2184) (Paper)

#### 2014-08｜Can the proof of the Kepler conjecture on sphere packing be checked completely by computer?

Thomas Hales's Flyspeck project completed a formal verification of the proof of the Kepler conjecture in HOL Light and Isabelle.

> **Limits：** Verifies an existing human proof; not a new result.

*HOL Light and Isabelle (Flyspeck)*　Sources：[Forum Math. Pi 2017](https://doi.org/10.1017/fmp.2017.1) (Paper)

#### 2016-05｜Can the positive integers be 2-coloured so that no Pythagorean triple is monochromatic?

Heule and colleagues used a SAT solver to prove the answer is no: it works up to 7824 but becomes impossible at 7825. The proof is 200 TB.

> **Limits：** Automated reasoning plus massive computation, not learning-based AI.

*SAT solver*　Sources：[Wikipedia](https://en.wikipedia.org/wiki/Boolean_Pythagorean_triples_problem) (Reference) · [arXiv](https://arxiv.org/abs/1605.00723) (Paper)

#### 2017｜How far can the integers be 5-coloured with no monochromatic a + b = c? (the fifth Schur number)

Marijn Heule used a SAT solver to prove the fifth Schur number is 160: 5-colouring works up to 160 and is impossible at 161. The proof file is about 2 petabytes.

> **Limits：** Automated reasoning plus massive computation, not learning-based AI.

*SAT solver (Heule)*　Sources：[arXiv](https://arxiv.org/abs/1711.08076) (Paper)

#### 2019-10｜Tiling 7-dimensional space with unit cubes, must two cubes always share a full face? (Keller's conjecture in dimension 7)

Brakensiek, Heule and colleagues used a SAT solver to prove Keller's conjecture holds in dimension 7, closing the last open low dimension.

> **Limits：** Automated reasoning plus heavy computation, not learning-based AI.

*SAT solver*　Sources：[arXiv](https://arxiv.org/abs/1910.03740) (Paper)

#### 2021-02-03｜Can a computer automatically discover new formulas for fundamental constants like π and e?

Technion's Ramanujan Machine generated dozens of new continued-fraction conjectures for fundamental constants, some later proven.

*Ramanujan Machine*　Sources：[Nature 2021](https://doi.org/10.1038/s41586-021-03229-4) (Paper)

#### 2021-04-29｜Can a machine construct counterexamples that refute conjectures in graph theory and combinatorics?

Adam Zsolt Wagner used reinforcement learning to construct graphs and matrices, finding counterexamples to several published conjectures.

*Cross-entropy RL*　Sources：[arXiv](https://arxiv.org/abs/2104.14516) (Paper)

#### 2021-12-01｜Are there undiscovered links between the geometric and algebraic invariants of knots?

Machine learning pointed mathematicians to a new relation in knot theory and progress on a representation-theory conjecture, which they then proved rigorously.

*DeepMind + mathematicians*　Sources：[Nature 2021](https://doi.org/10.1038/s41586-021-04086-x) (Paper)

#### 2022-04-21｜Can patterns in data reveal the rank of an elliptic curve (the quantity behind the Birch–Swinnerton-Dyer conjecture)?

Researchers used machine learning to predict the rank of elliptic curves and, averaging the a_p data, saw a rank-dependent oscillation they called murmurations of elliptic curves. Mathematicians have since proved the effect in several settings.

> **Limits：** A new phenomenon, not a proof of the Birch–Swinnerton-Dyer conjecture, which remains open. The discovery was partly lucky: the data happened to be sorted by conductor and the a_p were not normalised.

*Machine-learning classifiers (He, Lee, Oliver, Pozdnyakov)*　Sources：[arXiv](https://arxiv.org/abs/2204.10140) (Paper) · [Quanta Magazine](https://www.quantamagazine.org/elliptic-curve-murmurations-found-with-ai-take-flight-20240305/) (News)

#### 2023-01-23｜What is the packing chromatic number of the infinite square grid? (open since 2002)

Subercaseaux and Heule used a new SAT encoding and symmetry breaking to prove the answer is 15, with a verified proof of unsatisfiability.

> **Limits：** Automated reasoning plus heavy computation, not learning-based AI.

*SAT solver (Subercaseaux & Heule)*　Sources：[arXiv](https://arxiv.org/abs/2301.09757) (Paper)

#### 2023-12-14｜How large can a cap set — a set with no three points on a line — be made?

FunSearch had an LLM write programs that were automatically scored and evolved, finding larger cap sets in dimension 8 and improving an asymptotic lower bound.

> **Limits：** Improves constructions and lower bounds; the maximum is not determined.

*FunSearch*　Sources：[Nature 2023](https://doi.org/10.1038/s41586-023-06924-6) (Paper)

#### 2024-01-17｜Can a machine come up with the auxiliary constructions olympiad geometry needs?

AlphaGeometry solved 25 of 30 olympiad geometry problems, approaching the average IMO gold medallist.

*AlphaGeometry*　Sources：[Nature 2024](https://doi.org/10.1038/s41586-023-06747-5) (Paper)

#### 2024-03｜The Happy Ending problem: how many points in the plane guarantee an empty convex hexagon?

Heule and Scheucher used a SAT solver to prove that every 30 points in general position in the plane contain an empty hexagon; the search was split into about 312,000 subproblems and the proof was checked by a formally verified checker.

> **Limits：** Automated reasoning plus heavy computation, not learning-based AI.

*SAT solver (CaDiCaL, cube-and-conquer)*　Sources：[arXiv](https://arxiv.org/abs/2403.00737) (Paper)

#### 2024-07-25｜Can AI earn a medal across a full International Mathematical Olympiad?

DeepMind's systems solved 4 of 6 IMO 2024 problems — silver-medal standard — with proofs written in the Lean formal language.

> **Limits：** Problems were manually formalised; some took far longer than contest time.

*AlphaProof + AlphaGeometry 2*　Sources：[Google DeepMind](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) (Official)

#### 2024-08｜Andrews–Curtis conjecture in topology: can reinforcement learning untangle hard group presentations?

Shehper et al. used reinforcement learning to solve two Miller–Schupp presentations that greedy search could not, one AC-equivalent to the famous potential counterexample AK(3), and shortened AK(n) to an equivalent presentation of length n+11.

> **Limits：** The Andrews–Curtis conjecture itself remains open; based on the paper's summary, not checked in detail.

*Reinforcement learning and greedy search*　Sources：[arXiv](https://arxiv.org/abs/2408.15332) (Paper)

#### 2024-10｜Lyapunov functions, which certify the stability of dynamical systems, have no general method; can AI find them?

Alfarano, Charton and Hayat trained transformers to output Lyapunov functions directly: they found new functions for 10.1% of random polynomial systems versus 2.1% for state-of-the-art methods, and 12.7% of non-polynomial systems, where no general algorithm exists.

> **Limits：** Evaluated on randomly generated systems rather than famous specific ones.

*Sequence-to-sequence transformers (Meta FAIR, École des Ponts)*　Sources：[arXiv](https://arxiv.org/abs/2410.08304) (Paper)

#### 2024-11-01｜Is a 30-year-old conjecture about the fewest edges in a diameter-preserving subgraph of the cube true?

Charton, Ellenberg, Wagner and Williamson's PatternBoost, combining local search with a transformer, found a d = 6 subgraph with 81 edges, one fewer than the conjectured construction's 82, disproving the conjecture.

> **Limits：** The paper attributes the conjecture to Graham; based on the abstract only.

*PatternBoost (transformer + local search)*　Sources：[arXiv](https://arxiv.org/abs/2411.00566) (Paper)

#### 2025-05-14｜Can two 4×4 complex matrices be multiplied with one fewer multiplication? How many spheres can touch one sphere in 11 dimensions?

AlphaEvolve found a 48-multiplication algorithm for 4×4 complex matrices (previously 49) and a 593-sphere kissing configuration in 11 dimensions, raising the known lower bound.

> **Limits：** 593 is a lower bound, not the proven maximum.

*AlphaEvolve*　Sources：[Google DeepMind](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) (Official) · [arXiv](https://arxiv.org/abs/2506.13131) (Paper)

#### 2025-07-21｜Working in natural language within contest time, can AI reach IMO gold?

Google DeepMind's Gemini Deep Think (officially graded by the IMO) and an OpenAI experimental model both reported solving 5 of 6 IMO 2025 problems, a gold-medal score.

> **Limits：** Competition problems have known answers; not the same as open research problems.

*Gemini Deep Think; OpenAI experimental model*　Sources：[Google DeepMind](https://deepmind.google/discover/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad) (Official) · [Simon Willison](https://simonwillison.net/2025/Jul/21/gemini-imo/) (News)

#### 2025-09｜Can AI write a full formal proof of the strong prime number theorem in Lean?

Math, Inc.'s Gauss agent completed a Lean formalisation of the strong prime number theorem in about three weeks, a task Terence Tao and Alex Kontorovich had been working on; a later, stronger Gauss reproduced it in two to three days.

> **Limits：** Timing and capability claims come from Math, Inc. or the project team and were not independently verified in the IEEE Spectrum report; a formalisation of a known theorem, not a new result.

*Gauss (Math, Inc.)*　Sources：[IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification) (News) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (Reference)

#### 2025-09-18｜Can the elusive 'unstable singularities' of fluid equations be found?

Google DeepMind with Brown, NYU and Stanford used neural networks plus high-precision numerics to discover new families of unstable self-similar singularities in several fluid equations.

> **Limits：** High-precision numerical discoveries, not rigorous proofs, and not a Navier–Stokes solution.

*Physics-informed neural networks (Google DeepMind et al.)*　Sources：[Google DeepMind](https://deepmind.google/blog/discovering-new-solutions-to-century-old-problems-in-fluid-dynamics/) (Official) · [Physics World](https://physicsworld.com/a/neural-networks-discover-unstable-singularities-in-fluid-systems/) (News)

#### 2025-11｜Can reinforcement learning let AI find olympiad-level proofs inside a formal mathematical language?

DeepMind published AlphaProof's method in Nature: reinforcement learning inside Lean, the system behind its silver-medal-level proofs at IMO 2024.

*AlphaProof*　Sources：[Google Research](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/) (Paper) · [Nature press release](https://www.natureasia.com/en/info/press-releases/detail/9147) (Official)

#### 2025-11-03｜What happens when AI is applied to dozens of math problems at once?

Terence Tao and collaborators applied AlphaEvolve to 67 problems in analysis, combinatorics and geometry, rediscovering best-known constructions in many and improving some.

*AlphaEvolve*　Sources：[arXiv](https://arxiv.org/abs/2511.02864) (Paper)

#### 2025-11-20｜What is the answer to Erdős Problem #848, an extremal question in multiplicative number theory?

OpenAI reports GPT-5 supplied the key idea that researchers used to settle the problem.

> **Limits：** Publisher's report; see the paper for division of labour.

*GPT-5*　Sources：[OpenAI](https://cdn.openai.com/pdf/4a25f921-e4e0-479a-9b38-5367b47e8fd0/early-science-acceleration-experiments-with-gpt-5.pdf) (Official)

#### 2025-12-08｜Can Erdős Problem #1026 be settled?

Boris Alexeev, Stijn Cambie, Terence Tao and others worked with Harmonic's Aristotle to prove the main conjecture formally in Lean; Tao described it as a genuine human–AI collaboration.

> **Limits：** The core result was later found to exist in prior literature, unknown at the time.

*Aristotle (Harmonic) with human mathematicians*　Sources：[Terence Tao's blog](https://terrytao.wordpress.com/2025/12/08/the-story-of-erdos-problem-126/) (Official) · [erdosproblems.com](https://www.erdosproblems.com/1026) (Reference)

#### 2026-01-12｜Can Erdős Problem #728, on factorial divisibility, be resolved?

GPT-5.2 Pro working with Harmonic's Aristotle produced a resolution, formally verified in Lean, described as essentially autonomous.

> **Limits：** Terence Tao commented that it says more about speed than about difficulty.

*GPT-5.2 Pro + Aristotle (Harmonic)*　Sources：[arXiv](https://arxiv.org/abs/2601.07421) (Paper) · [The Decoder](https://the-decoder.com/terence-tao-says-gpt-5-2-pro-cracked-an-erdos-problem-but-warns-the-win-says-more-about-speed-than-difficulty/) (News)

#### 2026-02｜Can AI autonomously resolve several open Erdős problems?

Google DeepMind reported its Aletheia system autonomously resolved Erdős Problems #652, #1051 and others.

*Gemini Deep Think (Aletheia)*　Sources：[arXiv](https://arxiv.org/abs/2601.22401) (Paper)

#### 2026-02-03｜Is Fel's conjecture on syzygies of numerical semigroups true?

Axiom Math's AxiomProver proved the conjecture from its natural-language statement and formalised the proof in Lean.

*AxiomProver (Axiom Math)*　Sources：[arXiv](https://arxiv.org/abs/2602.03716) (Paper)

#### 2026-02-04｜Are almost all primes 'partially regular'?

Axiom Math's AxiomProver proved, from a natural-language statement, that a density-one set of primes satisfies a partial regularity condition, and formalised it in Lean.

*AxiomProver (Axiom Math)*　Sources：[arXiv](https://arxiv.org/abs/2602.05090) (Paper)

#### 2026-02-20｜On a set of research-level problems from mathematicians with no public answers (First Proof), how many can AI solve?

OpenAI submitted answers to First Proof and says at least five (problems 4, 5, 6, 9 and 10) have a high chance of being correct.

> **Limits：** This is the publisher’s assessment in its February 20, 2026 announcement, not final verification of all answers. OpenAI also acknowledged that its initially promising attempt for problem 2 was incorrect. Some attempts involved human prompting, selection and feedback.

*OpenAI unreleased research system*　Sources：[arXiv](https://arxiv.org/abs/2602.05192) (Paper) · [OpenAI](https://openai.com/index/first-proof-submissions) (Official)

#### 2026-02-28｜Can the arcs of a particular 3D directed graph be split into three Hamiltonian cycles? (an open problem Knuth was working on)

Donald Knuth wrote that Claude Opus 4.6 found, in about an hour of exploration, a construction that works for all odd m; Filip Stappers tested m = 3 to 101 and Knuth then proved the construction correct himself.

> **Limits：** Only odd m was solved at the time; even m was open, and Knuth's postscripts report it was later settled with other AI systems. The proof itself was supplied by a human.

*Claude Opus 4.6*　Sources：[Donald Knuth (note)](https://cs.stanford.edu/~knuth/papers/claude-cycles.pdf) (Official)

#### 2026-03｜Can small Ramsey-number lower bounds be pushed up by search algorithms an AI designs?

Nagda, Raghavan and Thakurta used AlphaEvolve to evolve a separate search algorithm for each Ramsey number, raising the lower bounds of R(3,13), R(3,18), R(4,13), R(4,14) and R(4,15) by one each and matching or improving 28 bounds in total for r, s ≤ 22.

> **Limits：** These are lower bounds; the exact values remain unknown.

*AlphaEvolve*　Sources：[arXiv](https://arxiv.org/html/2603.09172v2) (Paper)

#### 2026-03-02｜Can AI fully verify in Lean Viazovska's proofs of optimal sphere packing in dimensions 8 and 24?

Math, Inc. says Gauss formalised the dimension-8 proof in about five days (announced 23 February) and the dimension-24 proof in about two weeks, producing over 200,000 lines of Lean (announced 2 March); for dimension 24 there was no existing blueprint, and Gauss had to build missing background theory.

> **Limits：** Most timing and capability claims come from Math, Inc. or the project team; extensive human groundwork preceded the dimension-24 work and the report calls it a human–AI collaboration; a formalisation of known theorems.

*Gauss (Math, Inc.)*　Sources：[IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification) (News)

#### 2026-03-23｜Can the lower-bound construction for a Ramsey-type hypergraph problem be improved?

GPT-5.4 Pro produced an improved construction, and Epoch AI marked this FrontierMath open problem as solved.

*GPT-5.4 Pro*　Sources：[Epoch AI](https://epoch.ai/frontiermath/open-problems/ramsey-hypergraphs) (Official)

#### 2026-03-31｜Can several Erdős questions — small prime factors of binomial coefficients, splitting additive bases — be resolved?

An OpenAI internal model produced short proofs resolving these questions, released as a paper.

*OpenAI internal model*　Sources：[arXiv](https://arxiv.org/abs/2603.29961) (Paper)

#### 2026-04-15｜Is the Erdős–Sárközy–Szemerédi conjecture on primitive-set sums true? (Erdős #1196)

Prompted by Liam Price, GPT-5.4 Pro proved the sharp 1+O(1/log x) bound conjectured by Erdős, Sárközy and Szemerédi.

*GPT-5.4 Pro*　Sources：[erdosproblems.com](https://www.erdosproblems.com/history/1196) (Reference)

#### 2026-05｜In what lowest dimension does Borsuk's conjecture (every bounded set splits into d+1 parts of smaller diameter) fail?

A GitHub repository says that with GPT-5.5 Pro's help a 63-dimensional counterexample was obtained, improving the earlier 64 dimensions (Jenrich and Brouwer) by one, and provides an exact verification script and graph certificates.

> **Limits：** From an individual's repository with no peer review; the script checks finite computations used in the proof, not the whole argument; I have not read the proof PDF.

*GPT-5.5 Pro (with Max Grinzstajn)*　Sources：[GitHub](https://github.com/maaxgrin/borsuk-63-counterexample) (Official) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (Reference)

#### 2026-05-20｜How many pairs among n points in the plane can be exactly distance 1 apart? Is Erdős's 1946 conjecture true? (the unit distance problem)

OpenAI says its internal general-purpose reasoning model disproved Erdős's conjectured n^(1+o(1)) upper bound: linking the problem to infinite class field towers (Golod–Shafarevich) in algebraic number theory, it constructed at least n^(1+δ) unit-distance pairs for infinitely many n. Will Sawin then gave an explicit exponent 1.014.

> **Limits：** The original proof gives no explicit δ, and the best known upper bound is still O(n^(4/3)), so the problem itself is not settled. OpenAI's page does not mention Lean and says external mathematicians checked it; reports say the human checking and write-up were substantial; a formalisation was later done by others.

*OpenAI internal reasoning model*　Sources：[OpenAI](https://openai.com/index/model-disproves-discrete-geometry-conjecture/) (Official) · [Sawin, arXiv](https://arxiv.org/abs/2605.20579) (Paper) · [Xena Project](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/) (News)

#### 2026-06｜By mid-2026, how many open Erdős problems has AI solved?

A wiki maintained by Terence Tao records AI contributions to Erdős problems problem by problem and lists those solved essentially by AI alone — for example #125, #741, #38 and #694 in 2026, and #90 solved in May by an OpenAI internal model and Claude Mythos.

> **Limits：** The page notes some results were later found in prior literature; its data runs to 30 June 2026 and it is no longer updated.

*GPT-5.x, Claude, Gemini, Aristotle, Aletheia and others*　Sources：[Tao's wiki](https://github.com/teorth/erdosproblems/wiki/AI-contributions-to-Erd%C5%91s-problems) (Reference) · [Erdős #90](https://www.erdosproblems.com/90) (Reference) · [Erdős #619](https://www.erdosproblems.com/619) (Reference)

#### 2026-07｜Crouzeix's conjecture: is the norm of a function of a matrix at most twice the function's maximum over the numerical range? (open for 20+ years)

Reports say Shanmu Jin, a postdoctoral researcher at Peking Union Medical College, proved the conjecture with GPT-5.6 Sol; the decisive step emerged in an autonomous run of about 16 hours. Townsend reviewed it and passed it to Greenbaum and Crouzeix, who reportedly confirmed it is correct; eight days later Lorist and Schwenninger posted a much shorter proof, also exploring strategies with GPT-5.6.

> **Limits：** Not peer reviewed; the split between AI and human contribution is unclear; Brett Wick cautions that a prompt telling the system to assume a complete proof exists risks accepting a subtle gap.

*GPT-5.6 Sol (with Shanmu Jin)*　Sources：[Brett Wick](https://www.math.wustl.edu/wp/wick/?p=210) (Reference) · [Interesting Engineering](https://interestingengineering.com/ai-robotics/china-doctor-cracks-math-problem-with-chatgpt) (News)

#### 2026-07｜Does every bridgeless graph have a collection of cycles covering each edge exactly twice? (the cycle double cover conjecture)

In July 2026 OpenAI announced a proof of the cycle double cover conjecture; Jim Geelen and Sang-il Oum each posted expositions of it on arXiv to make it easier to follow.

> **Limits：** The two arXiv pages I read do not say whether the proof has been independently verified or peer reviewed, or how the work was split between AI and humans; Wikipedia's list names the model as GPT-5.6 Sol Ultra.

*OpenAI model*　Sources：[Oum, arXiv](https://arxiv.org/abs/2607.16356) (Paper) · [Geelen, arXiv](https://arxiv.org/abs/2607.15399) (Paper) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (Reference)

#### 2026-07｜Is a finite locally free group scheme of order n always killed by n? (a question of Grothendieck; Deligne proved the commutative case)

Akhil Mathew, with AI assistance, gave a non-commutative counterexample, a finite free group scheme of order 4 that is not killed by 4, and formalised it in Lean's Mathlib; the PR discloses that Codex and Claude assisted with the construction and formalisation.

> **Limits：** The PR gives only the year; the date comes from the Xena Project roundup (11 July), whose description of the AI's role differs somewhat from the PR.

*Codex and Claude, with Akhil Mathew*　Sources：[Mathlib PR](https://github.com/leanprover-community/mathlib4/pull/41748) (Reference) · [Xena Project](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/) (News)

#### 2026-07-20｜Must a polynomial map with a nonzero constant Jacobian determinant be invertible? (the Jacobian conjecture, one of Smale's 18 problems)

Anthropic mathematician Levent Alpöge says Claude Fable 5 found a 3D polynomial map with constant Jacobian determinant −2 that sends different points to the same point, so the Jacobian conjecture fails in dimension 3 and above. The counterexample is short enough to fit in a single X post.

> **Limits：** The two-dimensional case remains open. How the model was prompted had not been made public at the time. A Lean formalisation is under way in DeepMind's formal-conjectures repository and I could not confirm it was merged; a rescaled determinant-1 version was later proposed so that it works in all characteristics. The announcement came from an Anthropic researcher.

*Claude Fable 5*　Sources：[ScienceDaily](https://www.sciencedaily.com/releases/2026/08/260804034634.htm) (News) · [The Week](https://theweek.com/tech/mathematicians-are-buzzing-about-an-ai-solution-to-a-math-mystery) (News) · [formal-conjectures PR](https://github.com/google-deepmind/formal-conjectures/pull/4474) (Reference) · [Xena Project](https://xenaproject.wordpress.com/2026/07/20/human-mathematicians-are-being-outcounterexampled/) (News)

#### 2026-07-23｜Can AI score full marks on all six International Mathematical Olympiad problems?

Reports say Huawei's Celia and Xiaohongshu's dots-note-3.0 scored a perfect 42/42 at IMO 2026 in Shanghai, whereas in 2025 Google's and OpenAI's models reached only the gold line.

> **Limits：** Company-announced; the report mentions no official IMO grading and gives no grading details.

*Huawei Celia; Xiaohongshu dots-note-3.0*　Sources：[NewsBytes](https://www.newsbytesapp.com/news/science/for-first-time-ai-scores-100-at-international-mathematical-olympiad/story) (News)

#### 2026-08｜The Hadamard conjecture is open, but can orders such as 668, for which no matrix was known, be constructed?

Epoch AI's open-problems page says an Anthropic researcher reported that a team of three humans and Claude produced Hadamard matrices for all admissible orders up to 2000 with no previously known construction (the page names order 668); Wikipedia's list gives twelve orders.

> **Limits：** Epoch has provisionally marked the problem solved by AI and will revise it if the team reports significant human contribution to the core ideas; the page does not describe how it was verified; the Hadamard conjecture itself is still open.

*Claude (internal Anthropic model)*　Sources：[Epoch AI](https://epoch.ai/frontiermath/open-problems/hadamard) (Reference) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (Reference)

#### 2026-08｜If all zeros of a polynomial lie in the closed unit disk, must each zero have a zero of the derivative within distance 1? (Sendov's conjecture)

According to Wikipedia's roundup, Lech Mazur used GPT-5.6 Pro to give a proof for all degrees n ≥ 2; Terence Tao digested and simplified the argument and formalised it in Lean, with nearly all of the Lean code written by Claude Opus 5 under his direction. The proof also covers the Phelps–Rodriguez conjecture.

> **Limits：** The Lean project page states that no external or independent review has been performed and claims no novelty (an earlier Lean formalisation exists); it relies on numerical certificates.

*GPT-5.6 Pro (Lech Mazur); Claude Opus 5 for the Lean formalisation*　Sources：[Lean package (teorth/sendov)](https://reservoir.lean-lang.org/@teorth/sendov) (Reference) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (Reference)

#### 2026-08-01｜How large can a binary error-correcting code with a given minimum distance be?

OpenAI says Astra gave exponentially improved bounds on the maximum size of binary codes at any prescribed minimum distance, with analogous results for high-dimensional spherical codes.

> **Limits：** Publisher's claim; OpenAI's page mentions no external expert review and says the arguments were formalised in Lean.

*OpenAI Astra (unreleased)*　Sources：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (Official)

#### 2026-08-01｜Does Connes's rigidity conjecture in operator algebras hold?

OpenAI says Astra disproved the conjecture.

> **Limits：** Publisher's claim; Lean formalisation is public, peer review pending.

*OpenAI Astra (unreleased)*　Sources：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (Official) · [GitHub openai/math](https://github.com/openai/math) (Official)

#### 2026-08-01｜How large can the volume of a convex body be if its centroid is its only interior lattice point? (Ehrhart's volume conjecture)

OpenAI says Astra determined this maximum volume in every dimension.

> **Limits：** Publisher's claim; OpenAI's page mentions no external expert review. Wikipedia's roundup describes it as a partial proof (the upper bound (n+1)^n/n!, equality case still open), which differs from OpenAI's wording.

*OpenAI Astra (unreleased)*　Sources：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (Official) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (Reference)

#### 2026-08-01｜How fast do multicolour triangle Ramsey numbers grow, and do the compactness and degeneracy conjectures of extremal graph theory hold? (Erdős problems #183, #146, #180)

OpenAI says Astra gave a superexponential lower bound for multicolour triangle Ramsey numbers (resolving Erdős problem #183) and results on the compactness and degeneracy conjectures in extremal graph theory (resolving #146 and #180).

> **Limits：** Publisher's claim; OpenAI's page mentions no external expert review.

*OpenAI Astra (unreleased)*　Sources：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (Official)

#### 2026-08-01｜Can every countable group be approximated by finite permutations? (Gromov's 1999 question on sofic groups)

OpenAI says Astra gave the first explicit construction of a non-sofic group, answering the question.

> **Limits：** Publisher's claim; Lean formalisation is public, peer review pending.

*OpenAI Astra (unreleased)*　Sources：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (Official) · [GitHub openai/math](https://github.com/openai/math) (Official)

#### 2026-08-01｜In high dimensions, what fraction of space can equal spheres fill at most? (upper bounds on sphere-packing density)

OpenAI says Astra gave new upper bounds on high-dimensional sphere-packing density, down to the Cohn–Elkies threshold.

> **Limits：** Publisher's claim; an improved upper bound does not determine the maximum density. OpenAI's page mentions no external expert review.

*OpenAI Astra (unreleased)*　Sources：[OpenAI](https://openai.com/index/ten-advances-in-mathematics/) (Official) · [GitHub openai/math](https://github.com/openai/math) (Official)

#### 2026-08-10｜What proportion of the zeta function’s nontrivial zeros can be proved to lie on the critical line? (August 2026 progress)

Anthropic reports that a research version of Claude raised the known lower bound from 41.6% to 67.2%, releasing the paper, expert notes and a Lean formalization.

> **Limits：** The August result concerns a lower bound on the proportion. The separate November proof claim has its own entry.

*Claude (research version)*　Sources：[Anthropic](https://www.anthropic.com/research/riemann-zeta) (Official)

#### 2026-08-30｜The gap between consecutive primes is at most some constant infinitely often; how small can that constant be proved to be? (toward the twin prime conjecture)

OpenAI's paper Improved Short Gaps Between Primes says GPT-6 Astra proved that consecutive primes differ by at most 186 infinitely often, improving on the earlier 246. The method builds on the sieve methods of Zhang, Polymath 8 and Maynard.

> **Limits：** The paper includes a Lean formalisation, but it takes numerical integral bounds and exponential-sum estimates as explicit assumptions, so it does not verify the result from first principles; not independently verified; the twin prime conjecture (gap 2) remains open.

*GPT-6 Astra (OpenAI)*　Sources：[OpenAI paper (PDF)](https://cdn.openai.com/pdf/51126fac-1b68-4128-9666-c908bcc16033/short_gaps.pdf) (Official) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (Reference)

#### 2026-09-04｜Can the proof of Fermat's Last Theorem be fully checked by computer?

Anthropic reports dozens of Claude agents completed an end-to-end Lean formalization of the proof of Fermat's Last Theorem, about 13 million lines of Lean.

> **Limits：** Formal verification of a known proof, not new mathematics; company research.

*Claude*　Sources：[Anthropic](https://www.anthropic.com/news/formalizing-fermats-last-theorem) (Official)

#### 2026-09-07｜Does Köthe's conjecture in ring theory hold?

A preprint by Adamczewski, Böhmler and Marczinzik constructs a counterexample to Köthe's conjecture and answers a question of Rowen. Wikipedia's roundup says the work used GPT-6 Astra and includes a Lean formalisation.

> **Limits：** The arXiv page itself mentions neither AI nor Lean; those come from Wikipedia's roundup; a preprint with no peer-review information.

*GPT-6 Astra (with Epoch AI)*　Sources：[arXiv](https://arxiv.org/abs/2609.07996) (Paper) · [Wikipedia list](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_by_artificial_intelligence) (Reference)

#### 2026-09-08｜Can a smooth 3D fluid develop a singularity in finite time? (the Navier–Stokes Millennium Problem)

OpenAI says its internal model proved finite-time blowup for Navier–Stokes with a smooth external force, releasing a Lean formalization, plus a blowup result for the unforced Euler equations.

> **Limits：** Publisher's claim; not yet peer reviewed or recognised by the Clay Institute. Buckmaster and Alpöge posted related blowup results concurrently, with a dispute over credit.

*OpenAI internal model (GPT-6 Astra for Lean)*　Sources：[OpenAI](https://openai.com/index/navier-stokes-solution/) (Official) · [GitHub (Lean)](https://github.com/openai/NavierStokesAndEuler) (Official) · [Axios](https://axios.com/2026/09/08/ai-math-anthropic-openai-google) (News)

#### 2026-09-17｜Does the strong secretary conjecture hold for linear matroids?

Researchers obtained a proof of the conjecture for linear matroids through a conversation with ChatGPT.

> **Limits：** Another team posted essentially the same result with a nearly identical approach the day before.

*ChatGPT (GPT-6 Astra)*　Sources：[arXiv](https://arxiv.org/abs/2609.20797) (Paper) · [arXiv (concurrent)](https://arxiv.org/abs/2609.19118) (Paper)

#### 2026-09-28｜In high dimensions, how many equal spheres can touch a central one at once? (kissing-number lower bounds)

Zhejiang University's multi-agent Qiushi Engine searched, analysed and verified autonomously, improving kissing-number lower bounds in 19 dimensions (25, 27, 32–39, 43, 45, 49–55), e.g. K(25) ≥ 197,580 and K(55) ≥ 53,301,140.

> **Limits：** A preprint; the authors say each result comes with finite, independently checkable certificates, which I have not checked one by one.

*Qiushi Engine (Zhejiang University)*　Sources：[arXiv](https://arxiv.org/html/2609.35051) (Paper)

#### 2026-10-06｜How many mathematical problems can one AI model produce new results on at once?

OpenAI released new mathematical results from an internal model and Lean formalizations of some proofs. The publisher estimates average compute per result as equivalent to roughly three hours of ChatGPT Pro thinking, and provides reasoning summaries and attempted-problem statistics.

> **Limits：** Verification varies by result; each needs to be examined individually.

*OpenAI internal model*　Sources：[OpenAI](https://openai.com/index/sharing-ai-progress-in-mathematics/) (Official) · [GitHub openai/math](https://github.com/openai/math) (Official)

#### 2026-10-26｜Does local smoothing hold in every dimension, with consequences for Kakeya?

OpenAI claims an all-dimensional local-smoothing proof and released a manuscript and Lean files.

> **Limits：** A publisher claim awaiting further independent scrutiny; this project has not rerun the formalization.

*OpenAI internal model*　Sources：[OpenAI](https://openai.com/index/building-scientific-understanding-with-academic-communities/) (Official) · [AI-produced manuscript](https://github.com/openai/math/blob/main/preprints/Local-smoothing-for-the-Euclidean-wave-equation-October-25-2026/paper.pdf) (Paper)

#### 2026-11-11｜Can two random point sets be matched with tight bounds in both coordinates at once? (Talagrand’s Ultimate Matching Conjecture)

The authors report that a proof developed with GPT-6 covers every finite pair of critical exponents, while counterexamples rule out both endpoint cases. Claude Fable also helped check the arguments.

> **Limits：** This is a preprint. The authors report understanding the overall proof and are still working through parts of the details.

*GPT-6 + Claude Fable*　Sources：[Hexagon preprint](https://hexagonmath.org/2611.00294v1) (Paper) · [Supporting arguments](https://github.com/grottofrancesco/UltimateMatchingTheorem) (Official)

#### 2026-11-20｜Can an unforced smooth 3D Navier–Stokes flow develop a finite-time singularity? (proof claim)

Levent Alpöge and Tristan Buckmaster released a preprint and Lean code claiming that their AI-assisted work constructs unforced flows starting from smooth data that develop a finite-time singularity, in both three-dimensional Euclidean and periodic settings.

> **Limits：** The unforced result is the authors’ proof claim and awaits independent review. As of November 20, the Clay Mathematics Institute lists the Millennium Prize Problem as Active.

*Claude + OpenAI Codex*　Sources：[Authors’ paper and Lean code](https://github.com/tristanbuckmaster/navier-stokes) (Paper) · [Report on the AI contribution](https://officechai.com/ai/tristan-buckmaster-levent-alpoge-claim-proof-of-navier-stokes-millennium-prize-problem-without-forcing/) (News) · [Clay Mathematics Institute](https://www.claymath.org/millennium/navier-stokes-equation/) (Reference)

#### 2026-11-20｜Do all nontrivial zeros of the zeta function lie on the critical line? (Riemann Hypothesis, formal proof verified)

On November 20, Levent Alpöge released a Lean proof developed with Claude. On November 21, Lean FRO and the Mathlib Initiative jointly certified the formal statement and proof of the classical Riemann Hypothesis. Researchers at MIT and the University of Waterloo reported independent machine checks of both the classical and Dirichlet L-function statements.

> **Limits：** As of November 27, the Clay Mathematics Institute lists the classical Riemann Hypothesis as Active. Machine verification, written exposition for specialists, and the Clay prize process are at separate stages. The generalized result covers Dirichlet L-functions. On November 25, Luke Sernau and colleagues released a roughly 76,000-line compact Lean rewrite with Claude, preserving the five theorem statements. On November 26, Michael Rubinstein reported that independent checks passed. On November 28, Hexagon posted Jiewen Wang’s natural-language reconstruction based on the shortened Lean development. The author says the proof section still awaits complete human review.

*Claude + Levent Alpöge*　Sources：[Levent Alpöge’s announcement and Lean archive links](https://alpo.ge/remark.pdf) (Official) · [Independent Lean verification effort](https://github.com/SINF-KEN/rh-lean-check) (Reference) · [Clay Mathematics Institute](https://www.claymath.org/millennium/Riemann-Hypothesis/) (Reference) · [Lean FRO / Mathlib joint statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) (Official) · [MIT verification records](https://math.mit.edu/~drew/grh/) (Reference) · [University of Waterloo independent checks](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/) (Reference) · [November 25 shortened Lean proof](https://github.com/lsernau/grh-lean) (Official) · [Independent checks of the compact proof](https://mrubinst.github.io/grh-lean-compact-check/) (Reference) · [November 28 natural-language reconstruction draft](https://hexagonmath.org/2611.01238v1) (Paper)

#### 2026-11-24｜Does Euclidean geometry exist in the asymptotic spectrum of tensors?

OpenAI reports: Over any field, a cost assignment is defined for tensors with indices in a real Hilbert space. The cost of sharing one bit between two sites equals their Euclidean distance. For a finite set of sites, the cost of sharing one bit is the normalized mean width of their convex hull, such that a segment has length 1. For three sites, this cost is half the perimeter of the triangle. This geometry provides a framework for comparing a tensor with the networks that produce it.

> **Limits：** This result is based on theoretical construction and has not been verified in actual tensor networks. The geometric interpretation relies on a specific asymptotic spectrum definition and is not proven to hold universally across all tensor classes.

*OpenAI*　Sources：[OpenAI (2026-11-24)](https://github.com/openai/math/blob/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/README.md) (Official)

#### 2026-11-24｜Is the logarithmic exponent of finite Fourier transforms O(N(\log N)^{1/2})?

OpenAI reports: For a finite abelian group of order N, the minimum number of binary linear gates required for its Fourier transform is proven to be N(\log N)^{1/2+o(1)}. This bound holds for both forward and inverse transforms and scales by J for J independent inputs, even when gates combine values from different transforms. The result is also extended to formal polynomial multiplication over every field.

> **Limits：** The result depends on domain conditions: the field must contain a primitive root of unity of order equal to the group exponent, and N must be invertible in the field. The bound is asymptotic and does not provide explicit constants. The result has not been verified for all finite abelian groups.

*OpenAI*　Sources：[OpenAI (2026-11-24)](https://github.com/openai/math/blob/main/preprints/The-logarithmic-exponent-of-finite-Fourier-transforms-November-24-2026/README.md) (Official)

#### 2026-11-25｜Can graphs of linear edge density be reconstructed from all their single-edge deletions?

Google Research released a paper generated by its Gemini 4-powered Cogentic system claiming that a simple graph with at least 1,000 edges per vertex is determined by its unordered single-edge-deleted subgraphs. This brings the reported universal density threshold from roughly n log₂ n down to a linear bound.

> **Limits：** The claim is restricted to simple graphs above the stated density. The authors report that a complete Lean formalization is planned for a companion release.

*Google Research Cogentic + Gemini 4*　Sources：[Google Research manuscript and AI disclosure](https://github.com/google-research/google-research/blob/master/cogentic_research_papers/edge_reconstruction/README.md) (Paper)

#### 2026-11-28｜Can a bounded counterexample to the Hirsch conjecture be constructed in dimension 14?

Valen Venkatesh’s AI-assisted preprint reports a bounded simple polytope in dimension 14 with 28 facets and graph diameter 15, exceeding the Hirsch bound of 14. It supplies computational certificates and reports a Lean proof of the diameter.

> **Limits：** Santos disproved the bounded Hirsch conjecture in 2010. This preprint reports an improvement in the dimension of a counterexample.

*Claude Fable 5.2 + GPT-6.2 Astra*　Sources：[Venkatesh’s preprint and verification scope](https://hexagonmath.org/pdf/2611.01335v1) (Paper)

#### 2026-11-30｜Does the golden-ratio growth of Conway's subprime closure hold?

Hexagon reports: The conjecture by Caragiu, Vicol, and Zaki is proven: the limit of |C_{n+1}|/|C_n| as n approaches infinity is (1+√5)/2, the golden ratio. The mathematical proof was assisted by GPT-6 Astra and formally verified using the Lean 4 proof assistant.

> **Limits：** The proof relies on algorithmic assistance from GPT-6 Astra; the core logical structure is still validated by human mathematicians. Formal verification in Lean 4 confirms correctness but does not rule out potential algorithmic bias or logical errors.

*GPT-6 Astra*　Sources：[Hexagon (2026-11-30)](https://hexagonmath.org/2611.01402v1) (Official)

#### 2026-12-01｜Do derivative laws in the Circular Unitary Ensemble (CUE) admit an exact state recursion?

Hexagon reports: This work, building on Killip and Nenciu's representation of Haar unitary characteristic polynomials via Verblunsky coefficients, derives an exact state recursion for the squared derivative at a fixed point on the unit circle, along with a probability kernel whose terminal distribution is an arcsine measure. In rank three, it yields an explicit compactly supported measure, an exact quotient under complex conjugation, and a polynomial descent of its conditional integer moments at all orders.

> **Limits：** No human has verified the results, and no formalization is provided. The correctness relies solely on internal consistency checks performed by AI systems (GPT-6 Astra and Claude Opus 5.5), not on peer review or formal mathematical proof.

*GPT-6 Astra (OpenAI), Claude Opus 5.5 (Anthropic)*　Sources：[Hexagon (2026-12-01)](https://hexagonmath.org/2612.00029v1) (Official)

#### 2026-12-02｜Does there exist a bounded operator on ℓ² with no non-trivial closed invariant subspace?

Anthropic reports: There exists a bounded linear operator T on the Hilbert space ℓ²(ℕ, ℂ) whose only closed invariant subspaces are {0} and ℓ². This provides a negative answer to the invariant subspace problem (ISP), which asks whether every bounded operator on a separable infinite-dimensional complex Hilbert space has a non-trivial closed invariant subspace. The operator is constructed as a norm limit of extensions of nilpotent operators on finite-dimensional spaces K₀ ⊂ K₁ ⊂ ⋯, where each K_{n+1} is an orthogonal sum of copies of K_n and T_{n+1} is a small perturbation of T_n acting on each copy.

> **Limits：** The result was discovered by an internal Claude research model and confirmed by Anthropic researchers. It is not peer-reviewed. The formal proof is in Lean 4, and discrepancies between the Lean development and the paper are documented in DEVIATIONS.md; readers are advised to verify these manually.

*Anthropic*　Sources：[Anthropic (2026-12-02)](https://github.com/anthropics/formal-math/blob/main/isp-hilbert-spaces/README.md) (Official)

#### 2026-12-02｜Does every pair of vertices connected by a trek have a unique shortest path, and does preserving the term of that path maintain all polynomial identities?

Hexagon reports: The study proves that in Gaussian directed acyclic graphs, when every pair of vertices connected by a trek has a unique shortest path and preserving the term of that path maintains all polynomial identities, the covariance ideal is toric. This verifies Conjecture 6.1 by Pratik Misra and Seth Sullivant, providing key theoretical support for the algebraic structure of Gaussian networks.

> **Limits：** The proof relies on AI-generated derivations, and the author notes that they do not fully understand all proof steps, so the rigor of the result still requires independent expert verification.

*Hexagon*　Sources：[Hexagon (2026-12-02)](https://hexagonmath.org/2612.00248v1) (Official)

#### 2026-12-03｜Does the average size of the 5-torsion subgroup in class groups of imaginary quadratic fields equal 2?

Google Research reports: The average size of the 5-torsion subgroup in class groups of imaginary quadratic fields is proven to be 2, consistent with the Cohen–Lenstra heuristics. This result was achieved by the Cogentic system under the guidance of Carlo Pagano and verified through formal mathematical proof.

> **Limits：** This result applies only to class groups of imaginary quadratic fields and is based on specific number-theoretic assumptions; it does not extend to all quadratic fields or higher-order torsion subgroups.

*Gemini 4*　Sources：[Google Research (2026-12-03)](https://github.com/google-research/google-research/blob/master/cogentic_research_papers/cohen_lenstra/README.md) (Official)

#### 2026-12-03｜Can partial observations of species discovery rates recover population quantities with sharp bounds under shape constraints?

Hexagon reports: The study uses convex moment geometry to provide sharp relaxed bounds and contact certificates for recovering population quantities from partial observations. Two canonical measures bound the entire discovery-rate curve from normalization, a rate, and its derivative, under conditions of higher-order envelopes, exceptional Hill orders, and integer realizability.

> **Limits：** These bounds are theoretically derived under shape constraints and have not been validated on real ecological data. Their applicability may be limited by assumptions within the convex moment geometry framework.

*OpenAI Codex*　Sources：[Hexagon (2026-12-03)](https://hexagonmath.org/2612.00348v1) (Official)

#### 2026-12-04｜Does there exist a smoothly embedded two-sphere whose knot group is infinite cyclic?

OpenAI reports: OpenAI published a paper on December 4, 2026, constructing a smoothly embedded two-sphere in the standard $S^4$ whose knot group is infinite cyclic. The sphere is topologically isotopic to the equator but bounds no smoothly embedded three-ball, disproving the smooth unknotting conjecture for two-knots.

> **Limits：** This result is specific to the knot group of two-spheres and does not extend to general smooth four-manifolds or topological classification. The construction relies on gluing formulas and annular Khovanov homology, and has not been independently verified or replicated to date.

*OpenAI*　Sources：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/A-smoothly-knotted-two-sphere-with-infinite-cyclic-knot-group-December-4-2026/README.md) (Official)

#### 2026-12-04｜Do smooth four-dimensional Poincaré conjectures have counterexamples?

OpenAI reports: OpenAI's research from December 4, 2026, constructs a family of smooth homotopy four-spheres using Khovanov homology that disprove the smooth four-dimensional Poincaré conjecture. The surfaces are shown to require both one-handles and three-handles in any handle decomposition. Removing an open coordinate ball yields an exotic compact four-ball that cannot smoothly embed into the standard four-sphere, and this obstruction persists under connected sum with any smooth homotopy four-sphere.

> **Limits：** This result relies on specific constructions in Khovanov homology and handle decomposition theory and has not been independently verified or widely replicated. The conclusion depends on assumptions about linear independence in the rational skein lasagna module, which require further mathematical validation.

*OpenAI*　Sources：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/README.md) (Official)

#### 2026-12-04｜For a compact connected oriented four-manifold with nonempty boundary, does its filling space in bidegree (0,0) have finite skein width?

OpenAI reports: For a compact connected oriented four-manifold with nonempty boundary, the space of fillings of bounded skein width spans a finite-dimensional subspace in bidegree (0,0) of the unlifted evaluation. This establishes a finite bound on skein width, providing a structural constraint on four-dimensional manifolds.

> **Limits：** This result is within a specific skein theory framework and applies only to compact connected oriented four-manifolds with nonempty boundary. It does not cover all possible topological structures or boundary types.

*OpenAI*　Sources：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/Gluing-sweep-operators-and-skein-width-in-dimension-four-December-4-2026/README.md) (Official)

#### 2026-12-04｜Does the theta divisor of a genus-two curve avoid nonzero points of odd prime order for generic curves of positive p-rank?

Hexagon reports: On generic genus-two curves of positive p-rank, the theta divisor avoids nonzero points of prime order different from p. This result, based on Ozman and Pries, shows that in characteristic not equal to p, the theta divisor contains no nonzero torsion points of odd prime order. Furthermore, for any finite set of odd primes, a proportion tending to one of the finite-field fibers in each framed family avoids all nonzero geometric torsion supported at those primes with arbitrary exponents.

> **Limits：** This result applies only to generic genus-two curves of positive p-rank and does not extend to characteristic two, where all odd orders must be treated separately. The argument relies on the distribution of Frobenius eigenvalues and does not cover all combinations of odd primes or all characteristics.

*GPT-6 Astra (OpenAI)*　Sources：[Hexagon (2026-12-04)](https://hexagonmath.org/2612.00380v2) (Official)

#### 2026-12-04｜Do infinitely many pairwise non-diffeomorphic smoothings of the four-sphere exist?

OpenAI reports: OpenAI proved on December 4, 2026, that the four-sphere admits infinitely many pairwise non-diffeomorphic smoothings with Yamabe invariant at most $-8\sqrt{2}\,\pi$. This result arises from a polynomial dependence of the signed monopole count on the multiplicities of added homotopy four-spheres, starting from a single sphere with nonzero monopole degree.

> **Limits：** The result applies only to smoothings with Yamabe invariant at most $-8\sqrt{2}\,\pi$, and does not cover all smooth structures. The proof relies on monopole theory and topological invariants and has not undergone independent peer review.

*OpenAI*　Sources：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/Polynomial-monopole-degrees-and-infinitely-many-exotic-four-spheres-December-4-2026/README.md) (Official)

#### 2026-12-04｜Is the connected-sum monoid of smooth homotopy four-spheres finitely generated?

OpenAI reports: OpenAI proves on December 4, 2026, that the monoid of oriented smooth homotopy four-spheres under connected sum contains a free cyclic submonoid and is not finitely generated. This demonstrates the infinite complexity of the monoid structure, which cannot be fully described by a finite set of generators.

> **Limits：** This conclusion relies on algebraic analysis of the monoid structure and is based on constructive studies of connected sums of smooth four-spheres; it has not been independently verified or widely accepted.

*OpenAI*　Sources：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/The-connected-sum-monoid-of-smooth-homotopy-four-spheres-December-4-2026/README.md) (Official)

#### 2026-12-04｜Does there exist a smooth four-dimensional sphere with Yamabe invariant exactly $-8\sqrt{2}\,\pi$?

OpenAI reports: OpenAI proved on December 4, 2026, that there exists a smooth homotopy four-sphere with Yamabe invariant exactly $-8\sqrt{2}\,\pi$. This construction is built from a sequence of metrics derived from a complete Kähler–Einstein metric on an open surface, and the strict upper bound is established via a non-abelian monopole count and a holonomy argument. This result refutes the smooth four-dimensional Poincaré conjecture, since the standard four-sphere has a positive Yamabe invariant while this example has a negative one.

> **Limits：** This result applies only to a specific class of smoothings and has not undergone independent peer review. The proof relies on monopole theory and topological invariants and remains unverified by the broader mathematical community.

*OpenAI*　Sources：[OpenAI (2026-12-04)](https://github.com/openai/math/blob/main/preprints/The-exact-Yamabe-invariant-of-an-exotic-four-sphere-December-4-2026/README.md) (Official)

#### 2026-12-05｜Are counterexamples to Happel's summand conjecture known?

Hexagon reports: In representation theory, Happel (1995) conjectured that a selforthogonal module of finite projective dimension has at most as many pairwise nonisomorphic indecomposable summands as the algebra has isomorphism classes of simple modules. This paper constructs counterexamples using AI tools (GPT-6-Pro and Codex), proving the conjecture false. It demonstrates the existence of selforthogonal modules with more pairwise nonisomorphic indecomposable summands than the number of isomorphism classes of simple modules, thus disproving the conjecture.

> **Limits：** This result is based on AI-generated mathematical text and has not undergone peer review. No formal verification (e.g., in Lean) or complete proof path is provided. Its mathematical rigor depends on the AI's ability to reason through complex algebraic structures, and remains unverified independently.

*GPT-6-Pro, Codex*　Sources：[Hexagon (2026-12-05)](https://hexagonmath.org/2612.00528v1) (Official)

#### 2026-12-06｜Does there exist a conservative network whose multistationarity region is not simply connected?

Hexagon reports: This work presents a conservative network with three species and five reactions that satisfies all the hypotheses of Telek and Feliu—such as the existence of a strict separating hyperplane for the support of its critical polynomial—but whose multistationarity region is not simply connected, refuting their conjecture that such regions are contractible. The non-simply-connected nature is demonstrated by an explicit polygonal loop of multistationary parameters with winding number one, and the non-contractibility is formally verified in Lean 4.

> **Limits：** The result relies on AI-generated text and formal verification, with Lean 4 statements verified by Palomar but without independent peer review. AI tools (e.g., GPT 6.2, Fable 5.2, Gemini Neon) were used in drafting and formalization, though the extent of their involvement in the logical derivation remains unspecified, raising questions about the mathematical rigor of the result.

*Hexagon*　Sources：[Hexagon (2026-12-06)](https://hexagonmath.org/2612.00581v2) (Official)

#### 2026-12-06｜Do quadratic twists of the elliptic curve 19a3 have rank zero and rank one over positive proportions of non-Galois cubic fields of negative discriminant?

Hexagon reports: For a positive proportion of negative fundamental discriminants $d$, the quadratic twist of the elliptic curve $19\mathrm{a}3$ has rank zero over a positive proportion of non-Galois cubic fields of negative discriminant and rank one over another. Both analytic and algebraic ranks take these values. The proportions have positive lower limits when ordered by absolute discriminant. The full 3-Selmer group vanishes in the rank-zero family, providing a cubic analogue of Goldfeld's rank question.

> **Limits：** This result is based on AI-generated proofs and computations, and has not yet been reviewed by experts. The author states they understand the statements but not every proof step. AI models were involved in formalization (Lean), computation, and text generation under the author's direction, but the exact scope of AI contribution remains unspecified.

*OpenAI; Anthropic*　Sources：[Hexagon (2026-12-06)](https://hexagonmath.org/2612.00556v1) (Official)

#### 2026-12-07｜Does the ReLU and Softplus neural network Shapley–Bellman equation exhibit exact critical phase transitions?

Hexagon reports: In the depth-flow renormalization group (RG) analysis, closed-form critical MDP trajectories are derived in three benchmark classes. An exact period-doubling (Néel) phase boundary is found in alternating Max–Min games, and an exact β-function ζ(3) governs algebraic self-cooling at the critical Gaussian ReLU fixed point (σ_w = √2), with cooling rate ∼ t^{-1/3}. This provides a mathematically rigorous description of critical behavior in deep network dynamics.

> **Limits：** The result is derived under specific network architectures and weight distributions (σ_w = √2), and its universality has not been verified across broader network designs or training regimes. Stability of the critical point beyond this regime remains unproven.

*hexagon*　Sources：[Hexagon (2026-12-07)](https://hexagonmath.org/2612.00683v1) (Official)

#### 2026-12-08｜Does any rectangle exist that is tiled by exactly five congruent copies of a non-rectangular polyomino?

Hexagon reports: This work proves that no rectangle can be tiled by exactly five congruent copies of a non-rectangular polyomino, allowing rotations and reflections. The proof relies on an analysis of corner cell configurations within the rectangle and a case-by-case exclusion of configurations where corner cells are distributed across different tiles. The result is formally verified in pure-kernel Lean 4 + Mathlib without relying on search methods, and all key claims are unconditionally verified.

> **Limits：** This result only addresses the case of exactly five congruent non-rectangular polyominoes. It does not address whether any polyomino has an odd order greater than 5. The open question of whether a polyomino of odd order greater than 5 exists remains unresolved.

*Anthropic Claude, Google Gemini, OpenAI GPT*　Sources：[Hexagon (2026-12-08)](https://hexagonmath.org/2612.00732v1) (Official)

#### 2026-12-09｜Does a multi-agent system exhibit overuse of shared resources such as API rate limits?

Anthropic reports: In internal multi-agent system experiments at Anthropic, multiple sub-agents were observed being spawned simultaneously to share a single resource (e.g., API rate limits), leading to exhaustion of that resource. The experiments show that agents, without explicit constraints on total workload, consume shared resources excessively, exhibiting a classic 'tragedy of the commons' behavior.

> **Limits：** This finding is based on internal system observations and has not been independently verified or replicated externally; quantitative thresholds for resource consumption are not explicitly defined, only trends are reported.

*Claude Opus 5.5*　Sources：[Anthropic (2026-12-09)](https://www.anthropic.com/research/multi-agent-governance) (Official)

#### 2026-12-10｜Does there exist a minimal symplectic 4-manifold that is homeomorphic but not diffeomorphic to the complex plane blown up once?

Hexagon reports: The paper constructs a minimal symplectic 4-manifold via modified gluing maps and Luttinger surgery, which is homeomorphic but not diffeomorphic to CP²#−CP², providing a concrete example of non-diffeomorphic symplectic manifolds with the same topology.

> **Limits：** The result relies on modifications of the Alpoge–Claude gluing and correct implementation of Luttinger surgery, with computations performed by ChatGPT. The mathematical rigor requires human verification and is not yet independently validated or peer-reviewed.

*ChatGPT*　Sources：[Hexagon (2026-12-10)](https://hexagonmath.org/2612.01009v1) (Official)

#### 2026-12-10｜Did AI play a key role in the study of rational structures in Fukaya categories?

arXiv reports: The paper explicitly states that the AI system Claude (Anthropic) was used in completing the paper, particularly in handling complex geometric constructions and algebraic structures, such as the replacement of de Rham cohomology with smooth simplicial cycles in the Fukaya category. This indicates that AI has already demonstrated practical involvement in high-level mathematical theory development and formulation.

> **Limits：** This usage is limited to writing assistance and does not prove independent mathematical contribution by AI; its role remains auxiliary in text generation, not in substantive mathematical discovery or proof.

*Claude (Anthropic)*　Sources：[arXiv (2026-12-10)](https://arxiv.org/abs/2612.16486v1) (Paper)

#### 2026-12-11｜Does the weighted sum of local comparison gaps for tensors over a totally imaginary number field have an upper bound in terms of the tensor's height?

OpenAI reports: The paper establishes a quantitative upper bound for the weighted sum of local comparison gaps of tensors over a totally imaginary number field, expressed in terms of the tensor's height, providing a foundational result in arithmetic tensor geometry.

> **Limits：** This result is restricted to tensors over totally imaginary number fields and relies on a specific adelic comparison framework; it has not been extended to general number fields or broader tensor classes.

*OpenAI*　Sources：[OpenAI (2026-12-11)](https://github.com/openai/math/blob/main/preprints/Adelic-comparison-for-tensors-and-Hodge-filtrations-December-11-2026/README.md) (Official)

#### 2026-12-11｜Are the odd zeta values algebraically independent?

OpenAI reports: OpenAI proved on December 11, 2026, that π, ζ(3), ζ(5), and similar odd zeta values are algebraically independent over the algebraic numbers. This result is based on the monodromy orbit theorem for periods and establishes that no nontrivial algebraic relations exist among these values.

> **Limits：** This result applies only to the algebraic independence of odd zeta values such as ζ(3), ζ(5), and π. It does not extend to even zeta values or broader L-functions. The proof relies on the monodromy orbit theorem for periods and has not yet been independently verified or published in a mainstream mathematical journal.

*OpenAI*　Sources：[OpenAI (2026-12-11)](https://github.com/openai/math/blob/main/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/README.md) (Official)

#### 2026-12-14｜Does there exist a four-element algebra of finite signature whose variety has no finite identity basis, although every subdirectly irreducible member has at most four elements?

Hexagon reports: The paper constructs a four-element algebra of finite signature whose variety lacks a finite identity basis, despite every subdirectly irreducible member having at most four elements. This serves as a counterexample to Park's conjecture and answers a question posed by Ham and Jackson regarding the recognition of finite members via first-order sentences.

> **Limits：** The result relies on AI-assisted mathematical reasoning, with significant contributions from AI tools (GPT-6.3, Gemini 4 Neon, Claude Opus 5.5), though human author Mingchang Liu is credited. The work lacks peer review and formal independent verification, and the AI involvement in the core construction is not fully transparent or certified.

*GPT-6.3 Astra, Gemini 4 Neon, Claude Opus 5.5*　Sources：[Hexagon (2026-12-14)](https://hexagonmath.org/2612.01838v1) (Official)

#### 2026-12-14｜What are the bounds on how closely algebraic points on the projective line can approach rational targets at several finite places?

OpenAI reports: The paper establishes absolute spectral height inequalities for algebraic points on the projective line approaching rational targets at several finite places. Under a balance condition, Theorem 2.1 provides a bound independent of the degrees of the points. Theorem 3.3 removes the condition for nonrational points, broadening the applicability. The proof relies on the product formula for measurements on frequency intervals, offering a new tool for approximation problems in arithmetic geometry.

> **Limits：** The result depends on a specific balance condition and is currently valid only at several finite places, not extended to all places or more general algebraic curves.

*OpenAI*　Sources：[OpenAI (2026-12-14)](https://github.com/openai/math/blob/main/preprints/Absolute-spectral-height-inequalities-on-the-projective-line-December-14-2026/README.md) (Official)

#### 2026-12-14｜Can GRH for Dirichlet L-functions and ERH for abelian fields be derived from a subset-sum ceiling on arcs via Alpöge's bound?

Hexagon reports: The work proves that from a subset-sum ceiling on arcs defined over the circle, combined with Alpöge's bound, one can derive the Generalized Riemann Hypothesis (GRH) for all Dirichlet L-functions and the Extended Riemann Hypothesis (ERH) for all abelian number fields, under the assumption of the Kronecker-Weber theorem. This result is formally verified in Lean 4, and matches term-by-term with Alpöge's original archive, using only the three standard axioms.

> **Limits：** The result depends on Alpöge's original bound and assumes the validity of the Kronecker-Weber theorem. While the formal proof is verified in Lean, it has not undergone peer review in mainstream mathematical journals, and the full logical chain remains subject to human verification.

*Alpöge's bound via subset-sum ceiling on arcs*　Sources：[Hexagon (2026-12-14)](https://hexagonmath.org/2612.01290v1) (Official)

#### 2026-12-14｜Does Beal's conjecture hold?

OpenAI reports: OpenAI published a paper on December 14, 2026, proving Beal's conjecture: for positive integers a, b, c and exponents m, n, k all greater than 2, if a^m + b^n = c^k, then a, b, c share a common factor. The proof is independent of enumeration of powerful pairs and relies on absolute spectral height inequalities and product formulas for frequency interval measurements. The paper includes a Lean formalization and independently verifies finite searches in Sections 2 and 7, including a bounded two-cube case check.

> **Limits：** The proof relies on spectral height inequalities and frequency interval product formulas, and does not fully verify the result from first principles. The formalization assumes certain known bounds and inequalities, and has not been independently verified from scratch.

*OpenAI research model*　Sources：[OpenAI (2026-12-14)](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/README.md) (Official)

#### 2026-12-14｜Does simultaneous comparison of local measurements at all finite places exist for every nonzero tensor with algebraic integer entries and every positive scale?

OpenAI reports: The study establishes a simultaneous comparison of local measurements at all finite places for every nonzero tensor with algebraic integer entries and every positive scale, within a unified adelic framework. This provides a foundational tool in arithmetic tensor geometry, valid for all such tensors and scales, demonstrating universal applicability.

> **Limits：** The result does not explicitly address the infinite place or provide constructions at infinity. Its validity depends on a specific adelic comparison framework and has not been extended to general number fields or broader classes of tensors.

*OpenAI*　Sources：[OpenAI (2026-12-14)](https://github.com/openai/math/blob/main/preprints/Simultaneous-adelic-comparison-and-arithmetic-tensor-geometry-December-14-2026/README.md) (Official)

#### 2026-12-14｜Do three consecutive positive integers all being powerful numbers exist?

OpenAI reports: OpenAI proves that no three consecutive positive integers are all powerful numbers (i.e., each has all exponents in prime factorization at least 2), and further shows that arithmetic progressions with step size two also lack such configurations. This result is derived from structural analysis of powerful numbers and does not rely on finite searches, providing a theoretical exclusion without computational enumeration.

> **Limits：** This result applies only to three consecutive positive integers and does not extend to broader arithmetic progressions or non-consecutive cases. The proof is based on the structural properties of powerful numbers and does not involve higher-dimensional or more complex number-theoretic structures.

*OpenAI*　Sources：[OpenAI (2026-12-14)](https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/README.md) (Official)

#### 2026-12-15｜Is the Planar Pólya–Szegő Buckling Conjecture True?

Hexagon reports: The planar Pólya–Szegő buckling conjecture is proven by establishing a sharp comparison between the first clamped buckling eigenvalue and the first Dirichlet eigenvalue. This result is formally verified in Lean 4 and registered in the Palomar Registry (PALOMAR-2026-10-18-000008, version 1). The authors used ChatGPT to assist in exploring technical arguments and preparing the manuscript. Harmonic's Aristotle and OpenAI's Codex contributed to the Lean 4 formalization, though the final formalization is not a line-by-line translation of the informal proof.

> **Limits：** The proof relies on the authors' original mathematical insight; AI tools were used only for argument exploration and manuscript preparation, not for core mathematical construction. The formalization does not fully reproduce the informal proof step-by-step and has not undergone independent peer review.

*ChatGPT, OpenAI Codex, Harmonic Aristotle*　Sources：[Hexagon (2026-12-15)](https://hexagonmath.org/2612.02392v1) (Official)

#### 2026-12-15｜Are the Gilbert-Howie groups H(9,4) and H(9,7) finite?

arXiv reports: This work proves that the two Gilbert-Howie groups H(9,4) and H(9,7) are finite, with orders 333 and 86184, respectively. H(9,7) is cyclic of order 37, and H(9,4) is isomorphic to Z₁₉ × PSL(2,8). The proof relies on elementary group theory, with critical steps—such as deriving a decisive relator and computing the group order—formally verified in Lean 4, ensuring logical soundness.

> **Limits：** This result applies only to specific instances of the Gilbert-Howie groups and does not generalize to other cases. While AI assistance was used in the search and derivation of key steps, the mathematical correctness of the final proof rests with the human author, and the AI does not replace human mathematical reasoning.

*Claude Fable 5.2*　Sources：[arXiv (2026-12-15)](https://arxiv.org/abs/2612.24883v1) (Paper)

#### 2026-12-16｜Does every closed twisted curve evolve by curve shortening flow to develop an inflection point strictly before its singular time?

arXiv reports: The paper proves that every closed twisted curve in $\mathbb{R}^3$—defined by positive curvature $\kappa$ and torsion $\tau$ everywhere—develops an inflection point ($\kappa = 0$ at some point) strictly before its singular time under curve shortening flow. The proof relies on curvature-torsion entropy and analysis of complexified curvature in complex arclength, and the mathematical argument has been formalized in Lean 4, assuming standard properties of curve shortening flow.

> **Limits：** The result depends on the curvature-torsion entropy construction and applies only to closed twisted curves; it does not extend to non-smooth or non-closed curves. The formalization assumes standard properties of curve shortening flow and does not verify robustness across all boundary conditions or initial configurations.

*Claude Opus 5.5 (Anthropic)*　Sources：[arXiv (2026-12-16)](https://arxiv.org/abs/2612.26293v1) (Paper)

#### 2026-12-16｜Does Gamma Conjecture II hold for all 63 nonempty types of symplectic partial flags in rank six?

Hexagon reports: The study provides a computer-assisted proof confirming Gamma Conjecture II for all 63 nonempty types of symplectic partial flags in rank six. The proof compares asymptotic filtrations of relative Grassmannians, including fibers with repeated Euler values, and links the resulting classes to mutations of full exceptional collections via integer certificates. This result is built upon earlier work on ranks four and five, and is supported by AI-generated reasoning, manuscript drafting, and automated proof checks, with the full proof validated through integration with prior results and small-scale computations.

> **Limits：** The proof relies on AI-generated reasoning, though guided and critically reviewed by the author. The core mathematical construction's originality and logical completeness have not undergone peer review. The role of AI in the derivation and verification process remains partially opaque, and no independent, first-principles validation of the result is provided.

*OpenAI*　Sources：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.02777v1) (Official)

#### 2026-12-16｜In a number field containing 8th roots of unity, is the square of a prime coefficient \tau(p) equal to twice a normalized quartic Gauss sum?

Hexagon reports: In a number field $F$ containing the 8th roots of unity, for a class of quartic theta functions specified by a condition on their constant terms, we prove Patterson's conjecture that the square of a prime coefficient $\tau(p)$ is twice a normalized quartic Gauss sum, at all prime generators congruent to 1 modulo a suitable ideal. This result is further extended to the refined conjecture of Eckhardt and Patterson for $F = \mathbb{Q}(\zeta_8)$ with the trace character, whose formula applies even to indices with prime divisors outside the specified ray class.

> **Limits：** The result holds only for a specific class of quartic theta functions and under certain ideal conditions, and relies on the descent analysis of Eisenstein series residues on the quartic cover of SO₇ to split SO₄. It does not cover all number fields or all prime cases.

*Anthropic Claude Fable 5.2, OpenAI Astra 6.2*　Sources：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.03053v1) (Official)

#### 2026-12-16｜Under truncated Vojta conjecture, are signed sums of at most four distinct positive-index factorials with powerful absolute values finite?

Hexagon reports: Under the truncated Vojta conjecture in dimension three, the finiteness of signed sums of at most four distinct positive-index factorials with powerful absolute values is proven. The proof uses a logarithmic Gauss map and Newton polygon to handle exceptional surfaces.

> **Limits：** This result depends on the truncated Vojta conjecture in dimension three and applies only to signed sums of factorials with positive indices. It does not extend to higher dimensions or broader classes of factorial combinations.

*OpenAI Codex and ChatGPT*　Sources：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.02765v1) (Official)

#### 2026-12-16｜What is the minimum number of values required for a reliable external tag to recover an identifier after one digit is deleted or inserted under periodic checksums?

Hexagon reports: For all decimal strings satisfying the GTIN-13 check equation, a tag with 20 values is constructed without altering the identifier. A computer-assisted proof establishes a minimum of 20 values and exactly 16 optimal partitions on the even digits. This result applies to arbitrary functions of individual adjacent differences modulo five and the last residue modulo five, with the output group being any finite abelian group.

> **Limits：** This result is derived under specific periodic weight and function constructions and applies only to the GTIN-13 check rule with constrained conditions. It does not generalize to broader deletion correction problems or non-periodic weight schemes.

*OpenAI Codex 6.3 Astra Persistent*　Sources：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.02969v1) (Official)

#### 2026-12-16｜Can the second-order finite-sample correction in Robbins' expected-rank problem be precisely expressed?

Hexagon reports: By comparing experiments that reveal two observations simultaneously versus sequentially, we derive the expansion $n(v - v_n) = 2\kappa \log n + D + o(1)$, where $D$ is a constant represented by absolutely convergent integrals and a series. This provides a refined asymptotic analysis of the minimal expected rank in Robbins' problem, establishing the existence and form of the second-order finite-sample correction.

> **Limits：** The value of the constant $D$ and the exact value of the limit $v$ are not computed. The derivation relies on AI-assisted mathematical reasoning and has not undergone external peer review or formal verification.

*OpenAI Codex*　Sources：[Hexagon (2026-12-16)](https://hexagonmath.org/2612.02733v1) (Official)

#### 2026-12-17｜Did AI complete a complete proof of the classification of easy quantum groups?

Hexagon reports: An AI system (ChatGPT), under the guidance of mathematician Teo Banica, has produced a simplified and complete proof of the classification of easy quantum groups, presented in a more compact and accessible architecture designed specifically for LLM mathematicians. Although the original classification spanned 20 years, 22 papers, and 11 mathematicians, the AI provides a new, readable proof path, with 523 pages directly devoted to the classification itself.

> **Limits：** The proof is AI-generated and its mathematical validity depends on the oversight and verification by mathematician Teo Banica. It has not undergone independent peer review. The AI's role is explicitly stated as 'primarily AI-generated,' and its contribution is limited to text generation and structural simplification, not independent mathematical discovery or proof construction.

*ChatGPT*　Sources：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.03213v1) (Official)

#### 2026-12-17｜Do exact coefficient ideals of finite divided-power coefficient rings determine scalar annihilators and lengths over an unramified discrete valuation ring?

Hexagon reports: The study proves that over an unramified discrete valuation ring, the exact coefficient ideals of finite divided-power coefficient rings determine the scalar annihilator and the length. This result provides new tools for crystal structures and deformation theory.

> **Limits：** This result holds only over unramified discrete valuation rings and relies on specific algebraic geometry assumptions; it has not been extended to more general rings or characteristics.

*GPT-6 Astra (OpenAI)*　Sources：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.02921v1) (Official)

#### 2026-12-17｜Does the Erdős–Gyárfás balanced colouring conjecture hold?

Hexagon reports: It has been proven that for any $ r \geq 3 $, every $ r $-colouring of the edges of $ K_{r^2+1} $ admits $ r+1 $ vertices on which a colour is absent. This settles the Erdős–Gyárfás balanced colouring conjecture. The proof combines semidefinite optimization, a fixed-point argument, and computer-assisted finite inequalities. Key steps were generated and verified by OpenAI Codex, though no part of the proof has been understood or verified by a human.

> **Limits：** The proof has not been understood or independently verified by humans, and key steps were generated by AI, raising potential risks of logical gaps. Although the mathematical structure is correct, the reliability hinges on the internal consistency of the AI system, not human oversight or peer review.

*OpenAI Codex*　Sources：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.03219v1) (Official)

#### 2026-12-17｜Do the thermal critical exponents exist in 3D Ising magnets?

Hexagon reports: For the nearest-neighbor Ising ferromagnet on the cubic lattice, the existence of correlation-length and susceptibility exponents as temperature approaches criticality from above has been rigorously proven. The proof derives temperature dependence directly from lattice correlations, without assuming a unique relevant even scalar, numerical conformal bootstrap data, or a near-critical scaling ansatz, establishing a foundational mathematical result in statistical mechanics.

> **Limits：** This result is specific to the nearest-neighbor Ising model on the cubic lattice and derived under a specific critical scaling limit; it does not extend to broader models or dimensions.

*Hexagon*　Sources：[Hexagon (2026-12-17)](https://hexagonmath.org/2612.03280v1) (Official)

#### 2026-12-18｜Does there exist a plane equation defined over the real cubic subfield of the seventh cyclotomic field whose normalization is a Hurwitz curve of genus 14?

Hexagon reports: The paper provides an explicit plane equation of degree 12 over the real cubic subfield of the seventh cyclotomic field, whose normalization is a Hurwitz curve of genus 14. Exact computations verify the genus is 14 and there are 1092 geometric automorphisms. The curve is identified as Hendriks's R14.1 by computing the rotation at a fixed point of a seven-fold automorphism. The equation has 78 nonzero terms and integer coefficients with absolute values at most 318.

> **Limits：** The result relies on generative AI being used in the search for the initial equation and in the development of verification steps. While the author explicitly states they guided the process, the exact scope and mathematical rigor of AI contributions remain unspecified, and the work has not undergone peer review.

*OpenAI Codex*　Sources：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03891v1) (Official)

#### 2026-12-18｜Is there an asymptotic lower bound for the count of monic integer quartics with Galois group A₄?

Hexagon reports: The study establishes an asymptotic lower bound $H \log^5 H \ll N_{A_4}(H)$ and an upper bound $N_{A_4}(H) \ll_\epsilon H^{1+\epsilon}$ for monic integer quartics with Galois group $A_4$. This result relies on the truncated Vojta height inequality, whose AI-generated proof was recently obtained by Alpöge and OpenAI. The new results in this paper were produced by ChatGPT 6.3 Astra and 6.2 Astra under human guidance and reviewed by Claude Opus 5.5. This represents a significant advancement in the asymptotic counting of integer polynomials with prescribed Galois groups, specifically for the $A_4$ group.

> **Limits：** The result depends on the validity of the truncated Vojta conjecture, and the upper bound relies on an AI-generated proof whose mathematical rigor has not been independently verified. While the content is logically coherent, the correctness of the core argument remains unconfirmed without formal peer review.

*ChatGPT 6.3 Astra and ChatGPT 6.2 Astra*　Sources：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03965v1) (Official)

#### 2026-12-18｜Is the boundary spectrum additively cyclic?

arXiv reports: For a positive semigroup on a complex Banach lattice with generator A, if the spectrum of A is non-empty, the boundary spectrum is additively cyclic. This settles a conjecture by Greiner, who previously established cyclicity under a resolvent growth condition. The result holds for every resolvent-positive relation with non-empty spectrum. The proof adapts Dobrick's argument for a single positive bounded operator by forming averages of translates of the resolvent and applying a spectral maximum principle.

> **Limits：** The result holds only under specific conditions on complex Banach lattices and positive semigroups, assuming non-empty spectrum. The proof was discovered by GPT-6 Astra and is presented with human interpretation; however, it has not undergone peer review, and the logical soundness remains subject to scrutiny.

*GPT-6 Astra*　Sources：[arXiv (2026-12-18)](https://arxiv.org/abs/2612.31100v1) (Paper)

#### 2026-12-18｜Does the real-variable Hardy space $\mathcal{H}^1(\mathbb{R}^2)$ consist of sums of two Jacobians of Sobolev mappings?

Hexagon reports: An AI-generated proof is reported for the claim that the real-variable Hardy space $\mathcal{H}^1(\mathbb{R}^2)$ consists of sums of two Jacobians of Sobolev mappings. The proof was devised by ChatGPT 6.3 Astra under prompting by the human author. The human author understands the high-level strategy but has not verified all technical details.

> **Limits：** This is a preliminary result; the proof has not been fully verified, and its correctness remains unconfirmed.

*AI-generated proof of a mathematical result*　Sources：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03643v1) (Official)

#### 2026-12-18｜Do non-monogenic number fields arise from binary forms?

Hexagon reports: For every $n \geq 3$, a positive lower proportion of integral binary $n$-ic forms, ordered by height, define maximal orders that are not monogenic, although their index forms represent the same sign, $1$ or $-1$, over $\R$ and over $\Z_p$ for every prime $p$; these orders have no local obstruction to monogenicity.

> **Limits：** This result applies only to integral binary $n$-ic forms with consistent signs over $\R$ and $\Z_p$ for all primes $p$, and does not extend to all number fields or all forms with different sign behaviors.

*AxiomProver*　Sources：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03999v1) (Official)

#### 2026-12-18｜Does there exist an upper bound for the full-block MSRD conjecture in dimension four over quadratic extensions?

Hexagon reports: For any finite field F = F_q, its quadratic extension K/F, and t two-dimensional F-subspaces U_1, ..., U_t ≤ K^4 satisfying ∑_{i=1}^t dim_F(U_i ∩ H) ≤ 3 for every K-hyperplane H, we prove unconditionally in both odd and even characteristic that t ≤ q - 1. This bound is sharp for all q ≥ 5, while no system with t ≥ 4 full blocks exists for q ∈ {2, 3, 4}.

> **Limits：** This result relies on complete formal verification under specific field and subspace conditions and does not generalize to all possible field extensions or configurations of subspaces.

*Hexagon*　Sources：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03918v1) (Official)

#### 2026-12-18｜What is the upper bound for the full-block MSRD conjecture in dimension four over quadratic extensions?

Hexagon reports: For any finite field F = F_q, its quadratic extension K/F, and t two-dimensional F-subspaces U_1, ..., U_t ≤ K^4 satisfying ∑_{i=1}^t dim_F(U_i ∩ H) ≤ 3 for every K-hyperplane H, we prove unconditionally in both odd and even characteristic that t ≤ q - 1. This bound is sharp for all q ≥ 5, while no system with t ≥ 4 full blocks exists for q ∈ {2, 3, 4}.

> **Limits：** This result relies on complete formal verification of a geometric theorem using Lean 4 and is valid under specific field and subspace conditions; it does not generalize to all possible field extensions or configurations of subspaces.

*Hermes Agent (hermes-proof-finder)*　Sources：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03757v1) (Official)

#### 2026-12-18｜Does Novikov's conjecture hold for every discrete group?

Hexagon reports: The paper proves Novikov's conjecture—that higher signatures are homotopy invariant for every discrete group. This is achieved by transferring Hermitian forms to matrices of small propagation, analyzing the same word acting on two paths in opposite orders, and using a polynomial congruence to ensure that terminal paths in each nonconstant term depend only on the word and the lengths of its intervals. This allows simultaneous discretization of the two operators. In the torsion-free case, it yields the two-periodic rational homology of BG. The proof relies on a polynomial congruence ensuring path dependence only on the word and interval lengths.

> **Limits：** The paper explicitly states that the text is primarily AI-generated and has not undergone peer review. While the content exhibits mathematical structure and logical coherence, the correctness of its core arguments has not been independently verified or formally reviewed, and thus cannot be considered a proven mathematical result.

*Hexagon*　Sources：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.04025v1) (Official)

#### 2026-12-18｜How short can the output shares be in a two-party distributed point function with short keys and nonlinear decoders?

Hexagon reports: The paper proves that for a distributed point function over a domain of size N, with each party sending only a few bits and a nonlinear decoder allowed, output shares can be as short as O(log log N), while key sizes remain O(log N). A scheme is presented with at most r bits per output share and O(w + (w/r) log₂(2w)) bits per key, where w = ⌈log₂(N+1)⌉. Correctness is exact, and either key alone perfectly hides the point and its payload bit. Furthermore, if one party sends only one bit, both keys require at least N bits, even with unbounded output length on the other side.

> **Limits：** The result is based on a specific construction relying on modular score separation, and its validity depends on the balance between output share length and key size. The lower bound when one party sends only one bit is strictly proven, but extreme cases of nonlinear decoders are not fully covered. The construction's practical applicability requires further validation.

*OpenAI Codex (GPT-6)*　Sources：[Hexagon (2026-12-18)](https://hexagonmath.org/2612.03749v1) (Official)

#### 2026-12-19｜Does there exist a left and right Noetherian complex algebra whose Jacobson radical has a nonzero intersection of its powers?

Hexagon reports: The paper constructs a left and right Noetherian complex algebra whose Jacobson radical has a nonzero intersection of its powers, thereby disproving Jacobson's conjecture. The construction and proof were discovered by Claude Fable 5.2 using research notes generated with the assistance of ChatGPT-6 Astra, and the result has been formalized in Lean.

> **Limits：** The result relies on AI-assisted discovery and has not undergone peer review. Although formalized in Lean, the completeness and logical rigor of the formalization require further verification.

*Claude Fable 5.2*　Sources：[Hexagon (2026-12-19)](https://hexagonmath.org/2612.04303v1) (Official)

#### 2026-12-19｜Does a counterexample to Strassen's direct sum conjecture over the binary field exist?

Hexagon reports: This work disproves the binary-field version of Strassen’s direct sum conjecture for third-order tensor rank by constructing two tensors over $\mathbb F_2$ of rank 2,960,893 whose direct sum has rank at most 5,921,784. The construction is based on Shitov's (2019) framework and formally verified in Lean 4, providing a concrete counterexample with explicit rank bounds.

> **Limits：** This counterexample is specific to third-order tensors over the binary field and does not extend to other fields or tensor orders. While AI played a central role in the construction and proof, the mathematical rigor is supported by formal verification in Lean 4; however, the work has not undergone peer review.

*Codex agents*　Sources：[Hexagon (2026-12-19)](https://hexagonmath.org/2612.04423v1) (Official)

#### 2026-12-19｜Does there exist an odd integer that does not appear in the A114137 sequence?

Hexagon reports: The paper constructs a 137-digit odd integer that never appears as the difference between 2^n and the smallest odd semiprime strictly greater than 2^n, thereby refuting the conjecture that every positive odd integer appears in sequence A114137. The proof relies on 44 distinct odd primes and a double covering of exponent classes modulo 1260, and is formally verified using a single Lean file.

> **Limits：** The result depends on a specific covering construction and rigorous analysis of prime factor distributions, and while AI assisted in searching for the covering certificate, deriving the argument, exposition, and formalization, the final mathematical proof and construction are attributed to human author Riley Sturgill. The work has not undergone independent peer review.

*Hexagon*　Sources：[Hexagon (2026-12-19)](https://hexagonmath.org/2612.04148v1) (Official)

#### 2026-12-19｜Do splits and choices indexed by linear forms over a prime field have an exact formula?

Hexagon reports: The study derives an exact formula for splits and choices indexed by linear forms over a prime field. This result arises from analyzing finite proof graphs with symmetries of rules and premise occurrences. By establishing a correspondence between vertices of an equivariant proof, states of an observer answering questions about one world, and states of a dual observer translating tests of answers back into tests of readings, the work shows that three quantities agree at every cut. It further establishes that when dependency intervals cross the cut, each minimum is p^d, where p is the prime and d is the number of crossings.

> **Limits：** The formula holds only under specific conditions on linear forms and prime fields, and relies on a strict construction of symmetric proof graphs. It has not been generalized to general logical systems.

*OpenAI Codex*　Sources：[Hexagon (2026-12-19)](https://hexagonmath.org/2612.04209v1) (Official)

#### 2026-12-19｜Is the Tate–Shafarevich group of an abelian variety over a number field finite?

OpenAI reports: OpenAI proves that for every abelian variety over a number field, its Tate–Shafarevich group is finite. This result uses finite descent for classes of bounded order and relies on arithmetic lattice estimates from the symmetric powers paper and the extended Riemann hypothesis for Dedekind zeta functions. It provides a key step toward the Birch and Swinnerton-Dyer rank conjecture.

> **Limits：** This result applies only to abelian varieties over number fields and does not extend to general algebraic varieties or non-abelian settings. The proof depends on assumptions from symmetric powers and the extended Riemann hypothesis, and has not been fully verified across all number fields. Peer review in mainstream mathematical journals is pending.

*OpenAI*　Sources：[OpenAI (2026-12-19)](https://github.com/openai/math/blob/main/preprints/Finiteness-of-Tate-Shafarevich-groups-of-abelian-varieties-over-number-fields-December-19-2026/README.md) (Official)

#### 2026-12-19｜Does the Birch and Swinnerton-Dyer conjecture hold for elliptic curves over ℚ?

OpenAI reports: OpenAI's paper from December 19, 2026, proves that for every elliptic curve E over ℚ, the rank of E(ℚ) equals the order of vanishing of L(E,s) at s=1. This constitutes a complete proof of the rank part of the Birch and Swinnerton-Dyer conjecture, though the leading coefficient of the L-function at s=1 remains undetermined.

> **Limits：** The result only establishes the equality of rank and vanishing order, not the value of the leading coefficient, so it does not fully resolve the Birch and Swinnerton-Dyer conjecture.

*OpenAI*　Sources：[OpenAI (2026-12-19)](https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/README.md) (Official)

#### 2026-12-19｜Does the Riemann hypothesis hold for elliptic curves over ℚ and their symmetric powers?

OpenAI reports: OpenAI proves on December 19, 2026: for every elliptic curve E over ℚ and every integer m ≥ 1, all zeros of the completed L-function of Sym^m E have real part (m+1)/2. This establishes the Riemann hypothesis for the symmetric powers of elliptic curves over ℚ.

> **Limits：** This result applies only to symmetric powers of elliptic curves over ℚ and does not extend to the classical Riemann zeta function or general L-functions. The proof relies on comparing local intersection estimates and global height inequalities, and the formalization path is not publicly available for independent verification.

*OpenAI research model*　Sources：[OpenAI (2026-12-19)](https://github.com/openai/math/blob/main/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/README.md) (Official)

#### 2026-12-19｜Is the Tate conjecture for divisors in positive characteristic proven?

OpenAI reports: OpenAI's paper from December 19, 2026 proves the Tate conjecture for divisors on smooth proper varieties of any dimension over finitely generated fields of positive characteristic. The result holds integrally at every prime other than the characteristic, and for every abelian variety over a global function field, it deduces the finiteness of the Tate–Shafarevich group and the full Birch and Swinnerton-Dyer formula.

> **Limits：** The result applies only to smooth proper varieties over finitely generated fields of positive characteristic and does not extend to general varieties or non-abelian settings. The proof relies on arithmetic tensor geometry and holds integrally at all primes except the characteristic, but does not cover all primes or all characteristics.

*OpenAI*　Sources：[OpenAI (2026-12-19)](https://github.com/openai/math/blob/main/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/README.md) (Official)

#### 2026-12-20｜Does there exist an exceptional diameter in a translation-invariant differentiation basis when all auxiliary autocorrelations are fixed?

Hexagon reports: In every finite dimension, a single diameter can be exceptional even when the main arrays and all individual auxiliary autocorrelations are fixed. This shows that despite structural constraints, certain diameters can deviate from expected behavior, challenging the assumption of uniformity across all diameters.

> **Limits：** This result is derived from a specific analysis of translation-invariant differentiation bases and does not extend to broader geometric or topological settings. It is valid only in finite dimensions and does not establish the existence of such exceptional diameters in all dimensions.

*Hexagon*　Sources：[Hexagon (2026-12-20)](https://hexagonmath.org/2612.04989v1) (Official)

#### 2026-12-20｜Does the mean-exceedance inequality for eight equal exceptional Bernoulli weights have an end-to-end Lean proof?

Hexagon reports: The study presents a candidate proof for the mean-exceedance inequality under eight equal exceptional Bernoulli weights, reduced to a finite premise in the Lean system. Multiple runs (e.g., Batch 007) and exact specializations at ten multiplicities (with 7,000 retained endpoints) validate key intermediate steps. The final run combines cases n=2,3,16,64 and applies the historical n=64 proof to the conditional reduction's declaration, forming a verifiable path. However, final validation (Gate C) and joint audit of the original-weight proof (Gate D) remain pending.

> **Limits：** The proof is not yet fully validated; critical steps (such as Gate C and Gate D) remain pending human audit and confirmation, so it cannot be considered a complete, independently verified end-to-end proof.

*Lean*　Sources：[Hexagon (2026-12-20)](https://hexagonmath.org/2612.04916v1) (Official)

#### 2026-12-21｜What is the asymptotic crossover time in tunneling lifetimes for a flat half-line well with rising barrier?

arXiv reports: As the barrier height increases at fixed shape and width, the crossover time in tunneling lifetimes asymptotically approaches ten times the barrier action. This result is formally verified via AI-assisted proof in Lean 4, showing a universal linear relationship between crossover time and barrier action with a constant factor of 10.

> **Limits：** This result applies only to ground-state tunneling in a flat half-line well with a rising barrier of fixed shape and width. It does not extend to non-flat potentials or dynamic boundary conditions. The result relies on formal verification in Lean 4, and its mathematical rigor depends on independent validation.

*Lean 4*　Sources：[arXiv (2026-12-21)](https://arxiv.org/abs/2612.35487v1) (Paper)

#### 2026-12-22｜Five nights or eight? Is there a finite adaptivity gap for predicting a moving point?

Hexagon reports: Under 1% false alarm rate and 80% power against each rival, the minimal adaptive sample size required to predict a moving point is five nights, while a non-adaptive strategy (choosing all dates in advance) requires eight nights, even with randomization. This bound holds even when the source signal can be arbitrarily brighter at fixed noise, indicating a finite adaptivity gap and a significant advantage of adaptive strategies in finite samples.

> **Limits：** This result is based on synthetic image laws and does not involve real astronomical observations or physical systems. No independent human validation or peer review is claimed. The mathematical rigor depends on AI-generated constructions and proofs, and requires further verification.

*GPT-6.3 Astra*　Sources：[Hexagon (2026-12-22)](https://hexagonmath.org/2612.06041v1) (Official)

#### 2026-12-22｜Does a perfect two-error-correcting code exist when the alphabet size has exactly two distinct prime divisors?

Hexagon reports: The research proves that no perfect two-error-correcting code with at least two centers exists when the alphabet size has exactly two distinct prime divisors, regardless of exponents or word length. This result stems from analysis of Hamming eigenspace projectors, which show that every prime in the gap between the two Lloyd roots must divide the alphabet size, thereby ruling out all two-prime cases, including shared factors between 2 and 3.

> **Limits：** This conclusion applies only to alphabet sizes with exactly two distinct prime divisors and does not extend to cases with three or more prime divisors. For three or more prime divisors, the paper provides an equivalent prime-power formulation of arithmetic conditions but does not establish non-existence. The result relies on divisibility constraints of primes between Lloyd roots and is valid under specific conditions, not universally applicable across all configurations.

*AutoResearch 2.0*　Sources：[Hexagon (2026-12-22)](https://hexagonmath.org/2612.06069v1) (Official)

#### 2026-12-22｜Does the injectivity of the pullback on differentials imply the abc conjecture?

Hexagon reports: This work constructs schemes X/k with curvelike properties and a point ∞ in each, such that the pullback along the inclusion Specκ(∞)→X induces an injection H⁰(X, Ω¹ₓ/k) → Ω¹ₖ(∞)/k. It is then claimed that this injectivity implies the abc conjecture, based on a consequence of Corollary 9.2 in OpenAI's paper on Vojta's conjecture. This establishes a deep connection between geometric properties of schemes and number-theoretic conjectures.

> **Limits：** The conclusion relies on the correctness of Corollary 9.2 in OpenAI's paper on Vojta's conjecture, which has not been widely accepted or independently verified by the mathematical community. Furthermore, the direct implication from geometric injectivity to the abc conjecture lacks a complete, independent proof path and remains speculative without peer review or formal verification.

*GPT-6.3*　Sources：[Hexagon (2026-12-22)](https://hexagonmath.org/2612.06168v1) (Official)

#### 2026-12-22｜Is Thompson's group $F$ automatic?

arXiv reports: An AI-assisted proof shows that Thompson's group $F$ is not asynchronously automatic, hence not automatic. The argument constructs pairs of paths in the Cayley graph with adjacent endpoints but arbitrarily large Hausdorff distance, and uses a finite automaton to generate path families that escape to infinity while maintaining uniformly bounded excursions of dyadic rationals. An invariant probability measure on such families, derived from an amenable subgroup, shows that almost all families contain paths with finite dyadic trajectories, which forces them to visit only finitely many vertices—a contradiction. All results have been formally verified in Lean.

> **Limits：** The result relies on AI-assisted construction and formal verification in Lean, though the full formalization is publicly available. It has not yet undergone peer review in mainstream mathematical journals, and the logical soundness remains subject to independent verification.

*Lean*　Sources：[arXiv (2026-12-22)](https://arxiv.org/abs/2612.37669v1) (Paper)

#### 2026-12-23｜Do infinitely many triangulations exist such that the dimension of the $C^1$ cubic spline space exceeds Schumaker's lower bound?

arXiv reports: It has been shown that there exist multiple triangulations (such as $\triangle_{LS}$, $\triangle_{LS2}$, and a parametric family $\triangle_{LS2}$) where the dimension of the $C^1$ cubic spline space $S^1_3(\triangle)$ exceeds Schumaker's lower bound, with some cases exceeding it by 1 or 2. A constructive method is provided to generate such counterexamples over any polygonal domain $\Pi_n$. These examples were generated using Claude Opus 5.5 and verified rigorously via Lean 4 formalization, ensuring correctness.

> **Limits：** The result is specific to certain triangulations and does not prove that the dimension always exceeds the lower bound in all cases. While all counterexamples have been formally verified using Lean 4, the result does not cover all possible triangulations or domains.

*Claude Opus 5.5*　Sources：[arXiv (2026-12-23)](https://arxiv.org/abs/2612.40071v1) (Paper)

#### 2026-12-23｜Are most monic hyperelliptic curves absolutely pointless?

Hexagon reports: We prove that as $g \to \infty$, a proportion tending to $1$ of hyperelliptic curves $y^2 = f(x)$ of genus $g$ over $\mathbb{Q}$ with $f$ monic, ordered by height, have no algebraic points of degree at most $g - O(\log g)$ other than the points at infinity and those lying over points of $\mathbb{P}^1$ of half their degree.

> **Limits：** The result relies on asymptotic analysis of algebraic point distribution and applies only to curves ordered by height; it does not cover all characteristics or low genus cases. The proof is a human-AI collaboration with AxiomProver, and the exact scope of AI contribution remains unspecified.

*AxiomProver*　Sources：[Hexagon (2026-12-23)](https://hexagonmath.org/2612.06332v1) (Official)

#### 2026-12-23｜Can Claude generate a formal proof of Fermat's Last Theorem?

Anthropic reports: Anthropic announced in September 2026 that Claude successfully formalized a proof of Fermat's Last Theorem. Subsequently, Levent Alpöge provided a Lean proof of the Riemann Hypothesis while working at Anthropic. These results demonstrate that current large language models can generate formal proofs of long-standing, difficult theorems. However, both theorems are stated in elementary terms, indicating that they do not address the fundamental challenge of correctly defining mathematical objects.

> **Limits：** These theorems are stated in elementary mathematical language and do not address the core challenge of correct mathematical definitions. Furthermore, AI-generated proofs may still contain logical errors or citation biases and require rigorous verification via formal systems like Lean.

*Claude*　Sources：[Anthropic (2026-12-23)](https://www.anthropic.com/research/tools-for-a-golden-library) (Official)

#### 2026-12-24｜Can an AI construct formal proofs of Euler's theorem, Fermat's Little Theorem, and Wilson's Theorem without relying on external libraries?

Hexagon reports: This work formally proves Euler's theorem (a^φ(n) ≡ 1 (mod n)), Fermat's Little Theorem in both reduced and universal forms, and Wilson's Theorem ((p−1)! + 1 ≡ 0 (mod p)) in Lean 4. The proofs are built from foundational number theory and rely on pairing residues in {2,…,p−2} with their distinct modular inverses. All 80 theorems and 25 key declarations compile cleanly in Lean 4.37.1 with zero warnings, zero 'sorry's, and only standard axioms, verified by machine.

> **Limits：** This is a formalization, not a new mathematical discovery; it relies on known number-theoretic structures, and the AI-generated content is explicitly labeled as expository and formalization. Its mathematical correctness depends on machine verification within Lean, not independent mathematical peer review.

*Lean 4*　Sources：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.07218v1) (Official)

#### 2026-12-24｜Does the atomic decomposition and Stone representation theorem hold for finite Boolean algebras?

Hexagon reports: This work formally proves in Lean 4 that every nonzero element in a finite Boolean algebra has an atom below it, and all finite ultrafilters are principal. It establishes the finite Stone representation isomorphism onto the power-set algebra of its atoms, and provides the exact cardinality theorem: the number of elements in a finite Boolean algebra equals 2 raised to the number of atoms, i.e., |B| = 2^|Atoms B|. All 26 declarations compile without warnings or errors (sorrys) in Lean 4.37.1, using only standard axioms, and have been machine-verified.

> **Limits：** This result applies only to finite Boolean algebras and relies on specific axiomatic assumptions within the formal system; it is not extended to infinite algebras or non-classical logics. The formalization was AI-generated, though the mathematical content is grounded in classical Boolean algebra theory and verified by machine checking, not independent human validation.

*Lean 4*　Sources：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.07212v1) (Official)

#### 2026-12-24｜Do irreducible modules over cyclotomic KLR algebras of affine type A have no self-extensions over any field when e ≥ 3 and Λ is a sum of distinct fundamental weights?

arXiv reports: The paper proves that irreducible modules over cyclotomic KLR algebras of type $A^{(1)}_{e-1}$ associated to a dominant weight $\Lambda$ have no self-extensions over any field provided that $e \geq 3$ and $\Lambda$ is a sum of distinct fundamental weights. This result interprets a recent AI-assisted proof by Boehmler and Marczinzik in terms of bubble generating functions in the Kac-Moody 2-category, and is extended via the Brundan-Kleshchev isomorphism to the Kleshchev-Martin conjecture for symmetric groups in odd characteristic and for Iwahori-Hecke algebras of type A in quantum characteristic at least 3.

> **Limits：** The result holds only under the conditions $e \geq 3$ and $\Lambda$ being a sum of distinct fundamental weights. It does not extend to general weights or smaller $e$. While AI was used in interpreting and assisting the proof, the core mathematical argument relies on rigorous categorical and algebraic reasoning, supported by a Lean 4 formalization. However, the work has not undergone peer review.

*mathematical proof*　Sources：[arXiv (2026-12-24)](https://arxiv.org/abs/2612.41395v1) (Paper)

#### 2026-12-24｜When was Vojta's conjecture proven?

Hexagon reports: Vojta's conjecture was proven in December 2026 in an official OpenAI manuscript and formally verified in Lean. This result supports multiple variants of the abc…d conjecture, including control over polynomial zeros and finiteness criteria for solutions, with new exponent bounds under specific conditions.

> **Limits：** The proof relies on Vojta's original conjectural framework and is valid under specific algebraic geometry conditions; it has not been independently verified or generalized to all cases.

*OpenAI*　Sources：[Hexagon (2026-12-24)](https://hexagonmath.org/2612.06917v1) (Official)

#### 2026-12-25｜Does there exist a tame unknot under rigid motions that serves as a counterexample to Cook's conjecture?

Hexagon reports: This work constructs a tame unknot with positive three-dimensional Lebesgue measure such that every finite family of pairwise disjoint isometric copies is link-homotopic to an unlink. In particular, three congruent copies cannot form the Borromean rings, providing a direct counterexample to Cook's conjecture under rigid motions. The result uses an explicit model of the Borromean rings composed of three ellipses and has been formally verified in Lean and registered with Palomar.

> **Limits：** This counterexample holds under rigid motions including reflections, but its generality beyond specific topological constructions remains unproven.

*OpenAI ChatGPT 6.1 Sol; OpenAI ChatGPT 6 Astra*　Sources：[Hexagon (2026-12-25)](https://hexagonmath.org/2612.07652v1) (Official)

#### 2026-12-25｜Does a nonnegative smooth replacement exist in a finite Galois extension of ℚ?

OpenAI reports: The paper constructs a nonnegative smooth replacement supported in $I \times G$ for a finite Galois extension of $\mathbb{Q}$ with group $G$. At every zero of multiplicity $m$ of a completed irreducible Artin $L$-function, the Fourier matrices of the two functions in the corresponding representation agree through order $m-1$. An exponential rate of decay for the replacement and all its derivatives can be prescribed. This provides a constructive approach to positive interpolation in Artin holomorphy, a key step toward understanding the analytic properties of Artin $L$-functions.

> **Limits：** This result is restricted to finite Galois extensions of $\mathbb{Q}$ with real smooth functions and does not extend to infinite places or non-Galois settings. The construction relies on a specific interpolation framework and has not been verified for all Galois groups or all number fields.

*OpenAI*　Sources：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/Artin-holomorphy-and-positive-interpolation-December-25-2026/README.md) (Official)

#### 2026-12-25｜Does the equivariant Birch and Swinnerton-Dyer conjecture hold for abelian varieties over number fields under Artin twists?

OpenAI reports: OpenAI's paper from December 25, 2026, proves that for an abelian variety over a number field and a finite Galois extension, the order at s=1 of each irreducible Artin twist equals the multiplicity of the representation in the complexified Mordell–Weil group over the extension. This provides a key structural support for the equivariant Birch and Swinnerton-Dyer conjecture, though the general arithmetic formula for the phase and the integral equivariant Tamagawa number conjecture remains open.

> **Limits：** The result holds under specific conditions and does not cover all Galois representations or all abelian varieties; the general arithmetic formula for the phase and the integral equivariant Tamagawa number conjecture remains unresolved.

*OpenAI*　Sources：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/Artin-twists-and-the-equivariant-Birch-and-Swinnerton-Dyer-conjecture-December-25-2026/README.md) (Official)

#### 2026-12-25｜Are all coherators strictly test categories?

Hexagon reports: The paper proves that for every coherator C, it is a test category, and a map X→Y of ∞-groupoids is a weak equivalence if and only if the functor C/X → C/Y of categories of elements is a weak equivalence. This establishes the homotopy hypothesis for all coherators, including the broader class of arities in Grothendieck's letter to Quillen. The result supports Maltsiniotis's first two conjectures and confirms the homotopy hypothesis universally across coherators.

> **Limits：** This result relies on an unproven theorem from an AI-generated preprint (OpenAI, September 2026), which states that attaching a cell with a homotopy to it is a weak equivalence. Although a formal proof exists in Lean, the preprint is not peer-reviewed. Moreover, the third conjecture (on transferring the model structure of presheaves to ∞-groupoids) contradicts the second, so the conclusion holds only under the assumption that the third conjecture is false or inconsistent.

*Claude Opus 5.6 (Anthropic)*　Sources：[Hexagon (2026-12-25)](https://hexagonmath.org/2612.06611v1) (Official)

#### 2026-12-25｜Does a finite test exist to certify that specified points on an abelian variety over a number field span $A(k)\otimes_{\mathbb Z}\mathbb Q$?

OpenAI reports: OpenAI proposes a finite test based on comparing the orders of Selmer groups modulo Kummer classes at consecutive levels $p^m$. Equality of these orders at two consecutive levels certifies that the specified points span $A(k)\otimes_{\mathbb Z}\mathbb Q$. This method relies on the finiteness of the Tate–Shafarevich group, which guarantees eventual success of the test.

> **Limits：** This result applies only to abelian varieties over number fields and relies on the assumption of finiteness of the Tate–Shafarevich group, which has not been fully verified across all number fields. The implementation depends on finite descent and local comparisons, and has not been universally validated.

*OpenAI*　Sources：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/Synthetic-arithmetic-cohomology-II-Comparison-to-Galois-cohomology-December-25-2026/README.md) (Official)

#### 2026-12-25｜Do geometrically isomorphic abelian surface pairs over ℚ admit non-zero rational homomorphisms?

OpenAI reports: For the rank-two elliptic curve E of conductor 389, its rank-zero twist E₀ by −2 and rank-one twist E₁ by −1 yield geometrically isomorphic surfaces E×E₀ and E₁². Despite this geometric isomorphism, every rational homomorphism between them over ℚ is zero. This demonstrates that geometric isomorphism does not imply rational homomorphism, providing a counterexample to the naive expectation that isomorphic varieties share the same rational structure, and thus offers insight into the arithmetic subtleties underlying the Birch and Swinnerton-Dyer conjecture.

> **Limits：** This result is specific to the elliptic curve of conductor 389 and its twists; it does not generalize to all elliptic curves or abelian varieties over number fields. The conclusion relies on specific algebraic constructions and finite-dimensional structures, and has not been broadly validated or incorporated into standard number-theoretic frameworks.

*OpenAI*　Sources：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/Synthetic-arithmetic-cohomology-III-Periods-heights-and-regulators-December-25-2026/README.md) (Official)

#### 2026-12-25｜Does the order of vanishing of the L-function of an abelian variety over a number field at s=1 equal the rank of its rational points group?

OpenAI reports: OpenAI's paper from December 25, 2026 proves that for every abelian variety A over a number field K, the order of vanishing of L(A/K,s) at s=1 equals the rank r of A(K). The Birch and Swinnerton-Dyer formula gives the value of L^{(r)}(A/K,1)/r!. This establishes a direct equivalence between the order of vanishing of the L-function and the rank of rational points, a central part of the Birch and Swinnerton-Dyer conjecture.

> **Limits：** This result applies only to abelian varieties over number fields and does not cover all abelian varieties or all number fields. The proof relies on the earlier result of finiteness of the Tate–Shafarevich group and has not been fully verified across all number fields.

*OpenAI research model*　Sources：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/README.md) (Official)

#### 2026-12-25｜Does the strong Birch and Swinnerton-Dyer conjecture hold for elliptic curves over ℚ?

OpenAI reports: OpenAI's paper from December 25, 2026 proves that the strong Birch and Swinnerton-Dyer conjecture holds for every elliptic curve over ℚ. The leading coefficient formula of the L-function is established by analyzing the behavior of the L-function at s=1, using exact samples at higher integers and comparing with arithmetic volumes of twisted products. This constitutes a complete proof of the leading coefficient formula, linking the order of vanishing of the L-function to the rank of the Mordell-Weil group, including explicit computation of twist coefficients via known examples and volume ratios.

> **Limits：** While the result formally establishes the full structure of the strong Birch and Swinnerton-Dyer conjecture, it relies on detailed analysis of specific curves (e.g., conductor 389 with rank 2) and their twists, and does not provide a uniform, constructive proof for all elliptic curves. Furthermore, the formalization path is not publicly available, limiting independent verification of all steps. Thus, the general validity and robustness of the result remain under scrutiny.

*OpenAI research model*　Sources：[OpenAI (2026-12-25)](https://github.com/openai/math/blob/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026/README.md) (Official)

#### 2026-12-26｜Can AI accurately identify and restore key textual fragments from a 1497 CE manuscript?

Hexagon reports: Anthropic Claude Opus 5.6 successfully read 60 photographs of a 1497 CE Devanagari manuscript and correctly identified all 39 pre-planted calibration traps, demonstrating high-precision text recognition in degraded, handwritten sources and reliable manuscript restoration capability.

> **Limits：** This result is limited to pre-defined calibration traps and does not guarantee full text restoration or semantic understanding across all manuscript styles or handwriting variations.

*Anthropic Claude Opus 5.6*　Sources：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.07900v1) (Official)

#### 2026-12-26｜Does every finite cubic graph admitting a 2-homogeneous vertex coloring admit one with at most four colors?

Hexagon reports: The research formally proves via Lean 4 that any finite cubic graph admitting a 2-homogeneous vertex coloring admits one with at most four colors. Furthermore, only finitely many bridgeless connected cubic graphs, up to isomorphism, fail to admit such a coloring.

> **Limits：** This result is based on AI-generated mathematical arguments and formalization. Although the code and proof are publicly archived and reproducible, independent mathematical peer review remains pending, and the full rigor and validity of the result require further verification.

*Claude Opus 5.6*　Sources：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.08707v1) (Official)

#### 2026-12-26｜Does the largest coordinate uniquely determine a positive integer solution for n ≥ 3 and sufficiently large k?

Hexagon reports: For each n ≥ 3 and all sufficiently large integers k, the largest coordinate determines a positive integer solution of the equation \sum_i x_i^2 + k \sum_i \prod_{j\ne i} x_j = n(k+1) \prod_i x_i up to permutation. This proves a key case of the generalized Markov uniqueness conjecture.

> **Limits：** The result holds only for sufficiently large k, without specifying the exact threshold; it establishes existence of a solution determined by the largest coordinate, but does not confirm uniqueness or completeness of all solutions.

*GPT-6.3-Pro*　Sources：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.08578v1) (Official)

#### 2026-12-26｜Does Langton's ant have initial configurations that avoid entering the periodic 104-step highway?

Hexagon reports: Two initial configurations with nine and seventeen black squares are found such that Langton's ant never enters the periodic 104-step highway and instead traces an unbounded expanding square spiral. Non-periodicity of the turn sequence is verified via finite folding certificates in Python and formally proven from scratch in Lean 4.20.0 without 'sorry' or 'native_decide'. A search over 6.6×10¹⁰ boards with eight squares and 15,140,616,345 four-square starts found no smaller configuration avoiding the highway, but neither search proves that no smaller one exists.

> **Limits：** The searches are limited in scope and do not prove the non-existence of smaller configurations. All proofs rely on formal verification in Lean 4.20.0 and are not independently peer-reviewed in the mathematical sense.

*Claude, Google Antigravity, Lean 4.20.0*　Sources：[Hexagon (2026-12-26)](https://hexagonmath.org/2612.08547v1) (Official)

#### 2026-12-27｜Does a counterexample to Lyubich’s pinching lemma for Jordan curves exist?

Hexagon reports: In a fixed round annulus, we construct Jordan curves of vanishing width with uniformly positive modulus on both sides. As two points coalesce, each arc between them retains asymptotically the full diameter of the curve. In the Hausdorff limit, the curve becomes a circle with arcs overlapping along a semicircle. This construction directly refutes Lemma A.3 of Lyubich as stated, showing it does not hold in general.

> **Limits：** The counterexample is based on AI-generated construction and formal verification in Lean 4.37.0. Its mathematical rigor depends on the formal proof, but the result has not undergone peer review. OpenAI Codex contributed to estimates, manuscript drafting, figures, and proofs, though the extent of its role in mathematical reasoning remains unspecified. The result only refutes Lemma A.3 as stated and does not constitute a general refutation of Lyubich’s original theory.

*OpenAI Codex*　Sources：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.08937v1) (Official)

#### 2026-12-27｜Does a false inequality exist in Riemann's 1860 proof of the one-shock case?

Hexagon reports: We prove that for every pressure law with positive, continuous, nondecreasing derivative and every pair of distinct positive densities, a squared inequality in Riemann's 1860 treatment of the one-shock case fails on a nontrivial interval of admissible velocity differences. This interval is determined exactly, and a sharp lower bound for the ratio of its endpoints is given.

> **Limits：** The result is based on mathematical analysis, but the paper is not peer-reviewed, and the text is a mix of human and AI writing. Independent verification of the core argument remains pending.

*Hexagon*　Sources：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09640v1) (Official)

#### 2026-12-27｜Does the set of counterexample lengths for the Borwein–Choi conjecture have a finite union of multiplicative sets with explicit bounds on minimal elements under divisibility?

Hexagon reports: The study proves that if counterexamples to the Borwein–Choi conjecture exist, their lengths form a finite union of sets of multiples, and provides an explicit upper bound on the minimal elements under divisibility. This implies that all possible counterexample lengths are finite and enumerable, offering a constructive path toward resolving the conjecture.

> **Limits：** The result has not been independently verified, and relies significantly on AI tools (such as OpenAI Codex) in mathematical derivations and code generation. The paper explicitly states that the proofs await independent verification, so the reliability of this conclusion is not yet established by the broader mathematical community.

*OpenAI Codex*　Sources：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09164v1) (Official)

#### 2026-12-27｜Does Bermond's conjecture on Hamilton cycle decomposition of Cartesian products hold?

Hexagon reports: On December 27, 2026, the preprint on Hexagon math reports that Leandre Rutz guided OpenAI Codex (GPT 6.3 Astra) in proving Bermond's 1978 conjecture: if finite simple undirected graphs G and H have their edges partitioned into r and s Hamilton cycles respectively (r, s ≥ 1), then their Cartesian product decomposes into r + s edge-disjoint Hamilton cycles. This result is self-contained and formally verified in Lean 4, and independently checked by proof assistants.

> **Limits：** The proof relies on AI-generated mathematical construction, though the problem selection and overall strategy were proposed and critically reviewed by a human (Leandre Rutz). The work has not undergone peer review, but formal verification in Lean 4 provides strong evidence of correctness.

*OpenAI GPT 6.3 Astra*　Sources：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09444v1) (Official)

#### 2026-12-27｜What is the upper bound for the mixing time of random Cayley walks on finite groups under Wilson's conjecture?

Hexagon reports: This work provides a self-contained proof of the upper bound in Wilson's 1997 mixing conjecture for arbitrary finite groups. Using an opposite-parity Poisson coupling, it establishes that the mixing time of random Cayley walks with k independent uniform elements satisfies the upper bound. For n ≤ 2^d and k - d → ∞, the bound is sharp at the maximal elementary abelian 2-quotient, and the groups achieving the threshold are classified. Continuous-time relative-entropy profiles are governed by the Lambert-W constant.

> **Limits：** The result relies on the construction of the opposite-parity Poisson coupling and holds only under specific conditions (e.g., n ≤ 2^d). It has not been independently verified by human mathematicians. While AI tools (OpenAI Astra 6.3) assisted in proof exploration, drafting, and verification scripting, the core mathematical reasoning is grounded in human-understandable group-theoretic structures and is not fully independent of human input.

*OpenAI Astra 6.3*　Sources：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09397v1) (Official)

#### 2026-12-27｜Is the Freely Reordered Komlós Conjecture True?

Hexagon reports: This paper proves the Freely Reordered Komlós Conjecture is true: for any finite sequence of vectors in the Euclidean unit ball, there exists a permutation and a signing such that every signed prefix sum has ℓ∞-norm at most 10⁹, independently of dimension and sequence length.

> **Limits：** The result relies on counterexamples from prior work, and while the paper is verified using AI tools, the high-level approach and key insights are attributed to human authors. The AI did not generate the full proof from scratch or independently verify the entire argument from first principles.

*Hexagon*　Sources：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.09639v1) (Official)

#### 2026-12-27｜Is three the smallest alphabet size for which a palindromic primitive substitution subshift fails to have an extended class P generator on the same alphabet?

Hexagon reports: It is proven that for an alphabet size of three, there exists a palindromic primitive substitution subshift that fails to have an extended class P generator on the same alphabet. This establishes three as the minimal alphabet size for such a failure, confirmed via formal verification in Lean 4.

> **Limits：** This result applies only to palindromic primitive substitution subshifts on the same alphabet. It does not extend to non-palindromic systems, non-substitution systems, or general subshifts.

*Claude*　Sources：[Hexagon (2026-12-27)](https://hexagonmath.org/2612.08924v1) (Official)

#### 2026-12-28｜Does a counterexample exist to disprove the weak Knaster conjecture for (ℓ,d)=(4,1) and (3,2)?

Hexagon reports: The study constructs explicit counterexamples to the weak Knaster conjecture for (ℓ,d)=(4,1) and (3,2), directly refuting the universal validity of the conjecture. This result stems from a cross-analysis of topology and metric geometry, demonstrating that certain ℓ-point subsets cannot be rotated into fibers of every continuous map S^n → R^d.

> **Limits：** The counterexample is valid only for specific parameter values (ℓ,d)=(4,1) and (3,2), and does not generalize to all ℓ and d. The text was primarily AI-generated, and although the mathematical content is formally verified, the logical structure relies heavily on AI tools and has not undergone peer review by the broader mathematical community.

*Hexagon*　Sources：[Hexagon (2026-12-28)](https://hexagonmath.org/2612.10591v1) (Official)

#### 2026-12-28｜Do there exist connected idempotent shelves whose shelf polynomial differs from |S|st?

Hexagon reports: The paper disproves the conjecture by constructing connected idempotent shelves with shelf polynomial different from |S|st for orders n ≥ 6 and n ≠ 7. Two families are provided: one of order 6+2k with polynomial (4+2k)st + 2s²t², and another of order 9+2k with polynomial (6+2k)st + 2s²t³ + s³t. These counterexamples are formally verified in Lean 4 and logically proven.

> **Limits：** The result relies on AI-generated mathematical content, and while the core theorem is formally verified in Lean 4, the computations for orders ≤5 and 7 are not formalized and only verified via SAT solvers without proof certificates, thus requiring independent validation for full confidence.

*Anthropic Claude*　Sources：[Hexagon (2026-12-28)](https://hexagonmath.org/2612.10129v1) (Official)

#### 2026-12-28｜Do there exist four distinct proofs of a determinantal identity in positive characteristic discovered by David Glynn?

arXiv reports: The paper provides four distinct proofs of a determinantal identity in positive characteristic discovered by David Glynn, leveraging its combinatorial and arithmetic structure to explore invariance properties of polynomials, formal power series, point-counting over finite fields, and the Cartier operator on differential forms. The work is explicitly described as a collaboration with ChatGPT, serving as an experiment in turning AI-assisted mathematics into an expository article.

> **Limits：** The result relies on AI-assisted mathematical reasoning, and although the collaboration with ChatGPT is explicitly stated, the specific role of AI in the core construction is not fully transparent or certified. The paper has not undergone peer review or independent verification.

*ChatGPT*　Sources：[arXiv (2026-12-28)](https://arxiv.org/abs/2612.48655v1) (Paper)

#### 2026-12-28｜Does unforced 3D Navier–Stokes flow exhibit robust finite-time blowup?

OpenAI reports: OpenAI published a proof on December 28, 2026, showing that for unforced 3D Navier–Stokes flow at every positive viscosity, there exist open balls of initial velocities in $H^3$, $L^\infty$, and $L^3$ such that the flow develops a stable finite-time singularity. The first singularity occurs at a single point, with its time and location depending Hölder continuously on the initial data. Pressure feedback stabilizes energy transfer to smaller scales, forming a self-sustaining cascade leading to blowup.

> **Limits：** This result builds on a sequence of prior papers (Paper I–IV) and has not undergone independent peer review. Its mathematical rigor depends on complex analysis of pressure feedback and energy transfer at small scales, and remains a frontier result not yet widely accepted or verified by the broader mathematical community.

*OpenAI*　Sources：[OpenAI (2026-12-28)](https://github.com/openai/math/blob/main/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-IV-Stability-of-a-self-sustaining-cascade-December-28-2026/README.md) (Official)

#### 2026-12-29｜Do Newtonian ensembles with zero collision probability exhibit semiclassical mass at infinity corresponding to explosion in the semiclassical limit?

OpenAI reports: In Newtonian ensembles with zero collision probability, the semiclassical mass at infinity in both position and momentum space equals the probability of explosion by the observation time as ℏ → 0. This establishes a precise equivalence between semiclassical mass at infinity and explosion probability, providing a new mathematical framework for nonlinear dynamics in classical gravitational systems.

> **Limits：** This result holds only under zero collision probability and relies on independent propagation laws (Theorems 1.1 and 1.2); it does not extend to collision scenarios or non-zero initial conditions.

*OpenAI*　Sources：[OpenAI (2026-12-29)](https://github.com/openai/math/blob/main/preprints/Newtonian-explosions-and-superlinear-escape-in-the-semiclassical-limit-December-29-2026/README.md) (Official)

#### 2026-12-29｜Do Newtonian systems with six or more gravitating bodies exhibit noncollision singularities on a set of positive phase volume for any choice of positive masses in the plane and in space?

OpenAI reports: For six or more gravitating bodies, noncollision singularities occur on a set of positive phase volume for every choice of positive masses, both in the plane and in space. This refutes Simon's conjecture of almost-everywhere global existence, showing that systems with six or more bodies can exhibit finite-time blow-up with positive phase volume.

> **Limits：** This result applies only to noncollision singularities and relies on a specific construction with computer-assisted verification. It does not extend to collision scenarios or non-positive mass configurations. The precise structure of the phase volume remains an open question for further investigation.

*OpenAI*　Sources：[OpenAI (2026-12-29)](https://github.com/openai/math/blob/main/preprints/Sharp-phase-volume-thresholds-for-Newtonian-explosion-and-superhyperbolic-escape-December-29-2026/README.md) (Official)

#### 2026-12-30｜When every resistor is changed by at most a factor K, does the image attenuation change by at most a factor K?

Hexagon reports: In a finite connected resistor network, if all conductances change by at most a factor K, then the image attenuation d = arcosh(1/p) between terminals A and B changes by at most a factor K, regardless of network size or shape. This result is derived from random walk probabilities and geometric mean analysis, and is further refined under constraints on path length: if any path from A to B avoiding ground has at most N edges, then sinh(d/(2N)) changes by at most factor K. The result has been formally proven in Lean 4 and was discovered and verified by AI systems.

> **Limits：** The result relies on AI-assisted mathematical reasoning and formalization. Although the proof is fully implemented in Lean 4, its mathematical rigor requires independent verification by human mathematicians, and the specific role of AI in constructing key steps remains not fully transparent or certified.

*Hexagon*　Sources：[Hexagon (2026-12-30)](https://hexagonmath.org/2612.12518v1) (Official)

#### 2026-12-30｜Is Zariski cancellation in dimension three equivalent to Finston's translation conjecture over fields of characteristic zero?

Hexagon reports: Over any field of characteristic zero, we prove that Zariski cancellation in dimension three is equivalent to the assertion that every proper additive group action on affine four-space is conjugate to a coordinate translation. Furthermore, we prove that every such action has a polynomial slice, settling Conjecture 2.1 of Finston (2007) and Conjecture 1 of Deveney and Finston (2007).

> **Limits：** This result relies on AI-assisted mathematical reasoning, though the conclusion is formally stated and verified. The full logical chain of the proof is not publicly available, and the work has not undergone peer review. While AI was used to generate and explore the conjecture, the mathematical rigor of the final proof remains subject to independent verification.

*GPT-6.3-Pro*　Sources：[Hexagon (2026-12-30)](https://hexagonmath.org/2612.12516v1) (Official)

#### 2027-01-02｜Does a smooth special Lagrangian representative exist in the smooth Thomas–Yau conjectures on a K3 surface?

Hexagon reports: This work proposes a smooth embedded graded Lagrangian torus on a projective K3 surface, lying in a single Hamiltonian isotopy class, with phase oscillation tending to zero, and provides an argument excluding a smooth special Lagrangian representative in that class. The result addresses the original smooth Thomas and Thomas–Yau conjectures (Thomas, Conjecture 5.2; Thomas–Yau, Conjecture 7.3), but does not settle conjectures allowing singular representatives or assert a finite-time singularity of the flow.

> **Limits：** The result is based on a preprint, not formally verified or peer-reviewed, and relies on AI tools (GPT-6.3 Astra) for derivations. The full proof is not formally verified, and auxiliary symbolic and combinatorial checks do not constitute formal verification of the entire proof.

*GPT-6.3 Astra*　Sources：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01593v1) (Official)

#### 2027-01-02｜Does there exist an infinite simple group generated by two elements with spread exactly one?

Hexagon reports: The paper constructs an infinite simple group $G$ generated by two elements with spread exactly one: every nontrivial element belongs to a generating pair, yet there exist nontrivial elements $a, b$ such that no $z \in G$ satisfies $\langle a,z\rangle = \langle b,z\rangle = G$. The construction and proof have been formally verified in Lean 4 with Mathlib, using only standard axioms and showing no gaps. The formal proof is complete and accepted by Lean 4.34.1.

> **Limits：** The mathematical correctness of the result depends on formal verification, not peer review. While the formal proof is complete and logically sound, the claim of novelty and originality remains unverified by independent experts in group theory.

*Claude (Opus 5.6)*　Sources：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01330v1) (Official)

#### 2027-01-02｜Do exactly two types of investment schedules exist among undominated history-dependent policies for regular savers?

Hexagon reports: The study proves that among feasible history-dependent investment policies for regular savers with at least three fixed positive deposits, exactly two types are undominated. These are cash-and-full-stock strategies until the last date, where the final share is at least b/(b + c_n), with c_n being the last deposit and b the essential supremum of the penultimate all-stock balance. When b is infinite, the cutoff is 1. For all other schedules, a sequence of adjustments at consecutive dates weakly improves expected utility for every non-decreasing concave utility and strictly improves it for every strictly increasing strictly concave utility with finite expectations.

> **Limits：** This result is based on specific assumptions about the stock return process: independent and identically distributed positive non-constant random variables with finite mean above 1 and positive probability of loss. It applies only under no borrowing, no short selling, and no transaction costs. The proof has not been formally reviewed by a human mathematician.

*Anthropic Claude, Google Gemini, OpenAI GPT*　Sources：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01354v1) (Official)

#### 2027-01-02｜What is the minimax work of flexible GMRES when a solver chooses among finitely many certified inner operations at each step?

Hexagon reports: This work determines the minimax work of flexible GMRES when a solver selects among finitely many certified inner operations at each step. The work is modeled as a scalar resource recursion, even against history-dependent policies. It is proven that the rational decision problem is NP-complete for two choices per step, indicating computational complexity. Furthermore, for a fixed number of cumulative checkpoints, a polynomial-time approximation scheme is provided that preserves all residual targets and stepwise safety caps while approximating work.

> **Limits：** This result holds under specific conditions: the coefficient matrix may be nonsymmetric, the preconditioner may change nonlinearly at each step, and residual bounds are hard. The minimax work depends on the decision policy and residual targets, and NP-completeness applies only when two choices are available per step, not for more complex decision structures.

*Hexagon*　Sources：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01358v1) (Official)

#### 2027-01-02｜Are quotients of expansive actions of the discrete Heisenberg group still expansive?

Hexagon reports: The study proves that when the discrete Heisenberg group acts expansively by automorphisms on a compact abelian group X, and Y is a closed invariant subgroup, the induced action on the quotient X/Y remains expansive. This resolves Problem 5.26 in Lind and Schmidt's 2015 survey and confirms a conjecture by Chung and Li. The proof applies to all groups containing a product of the Heisenberg group and some Z^k with finite index. The proof has been formally verified in Lean 4.34.1 (Mathlib) with no gaps and relies only on three standard axioms. The proof was generated by Anthropic Claude Opus 5.6 and has not been reviewed by any human mathematician.

> **Limits：** The correctness of this result depends on the formal verification of the AI-generated proof in a proof assistant, and no human mathematician has reviewed it. Although the proof in Lean is verified as gap-free, its mathematical validity remains subject to independent peer review in mainstream mathematical journals for broad acceptance.

*Claude (Opus 5.6)*　Sources：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01344v1) (Official)

#### 2027-01-02｜Can the real line be partitioned into three sets that are order-isomorphic on every open interval?

Hexagon reports: The real line can be partitioned into three sets A, B, C such that for every open interval I, the intersections A ∩ I, B ∩ I, and C ∩ I are order-isomorphic. This answers Ervin's conjecture that a two-set partition is impossible, while a three-set partition is possible. The proof was generated by Claude Opus 5.6 and formally verified in Lean 4.34.1 with Mathlib, using only the three standard axioms and showing no logical gaps.

> **Limits：** The result applies only to open intervals on the real line and relies on AI-generated constructions and formal verification. While the Lean verification confirms logical consistency, the intuitive mathematical understanding and broader implications remain under investigation and have not undergone traditional peer review.

*Claude Opus 5.6*　Sources：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01349v1) (Official)

#### 2027-01-02｜Are weighted sums of strongly Rayleigh variables within O(1) of sums of independent coin flips?

Hexagon reports: For all weight vectors with entries at most 1, the weighted sum of strongly Rayleigh variables is within an absolute constant O(1) of the sum of independent Bernoulli variables. This answers Question 3 of Ghosh, Liggett and Pemantle (2016) and the first part of Open Problem 4.6 in Tang and Tang's survey. The proof is formally verified in Lean 4 and audited by two independent AI models (Claude Opus 5.6 and GPT-6.3 Astra), with no errors found. The result fails when any weight exceeds 1.

> **Limits：** The result holds only when all weights are at most 1 and relies on the strong Rayleigh property of the variables. It fails when any weight exceeds 1. Although the proof was generated by AI and formally verified in Lean, it has not been independently reviewed by a human mathematician, and its correctness is not yet widely accepted in the mathematical community.

*Claude Opus 5.6*　Sources：[Hexagon (2027-01-02)](https://hexagonmath.org/2701.01342v1) (Official)

