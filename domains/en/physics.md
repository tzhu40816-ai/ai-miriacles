<!-- 本文件由 scripts/build-docs.mjs 从 data/events.json 自动生成，请勿手工修改。 / Auto-generated from data/events.json; do not edit by hand. -->

# Physics: problems AI has solved

19 entries · [← Back to README](../../README.md)

#### 2009-04-03｜Given only motion data, can a machine find the physical law that describes it?

Schmidt and Lipson used symbolic regression to recover conservation laws such as energy from experimental data on pendulums and oscillators.

> **Limits：** Rediscovery of known laws, not new physics.

*Eureqa (symbolic regression)*　Sources：[Science 2009](https://doi.org/10.1126/science.1165893) (Paper)

#### 2015-09-09｜How do you design an experiment that produces complex high-dimensional entangled quantum states?

Krenn et al.'s program MELVIN automatically searched optical setups and found designs humans had not thought of; some were later built in the lab.

*MELVIN*　Sources：[arXiv](https://arxiv.org/abs/1509.02749) (Paper) · [PRL 2016](https://doi.org/10.1103/PhysRevLett.116.090405) (Paper)

#### 2016-06-07｜Can quantum many-body states, whose size grows exponentially, be represented and computed more efficiently?

Carleo and Troyer represented wavefunctions with neural networks and obtained high-accuracy ground states and dynamics for several 1D and 2D spin models.

> **Limits：** Specific models, not a general solution of the many-body problem.

*Neural-network quantum states*　Sources：[arXiv](https://arxiv.org/abs/1606.02318) (Paper) · [Science 2017](https://doi.org/10.1126/science.aag2302) (Paper)

#### 2017-02｜Can a neural network identify phases of matter without hand-picked order parameters?

Carrasquilla and Melko trained neural networks to tell ordered from disordered phases directly from spin configurations and to locate the phase transition.

*Neural networks (Carrasquilla & Melko)*　Sources：[Nature Physics 2017](https://doi.org/10.1038/nphys4035) (Paper)

#### 2020-01｜Can a neural network discover a physical concept such as heliocentrism from observations alone?

Iten et al.'s SciNet learned a sun-centred representation from planetary sky positions and found the minimal number of variables needed to describe the system.

> **Limits：** Rediscovery of known concepts in simple systems.

*SciNet*　Sources：[PRL 2020](https://doi.org/10.1103/PhysRevLett.124.010508) (Paper)

#### 2020-04-15｜Can symbolic regression rediscover 100 equations from the Feynman Lectures on Physics from data?

Udrescu and Tegmark's AI Feynman combined neural networks with physics-inspired simplification and rediscovered all 100 test equations, versus 71 for the previous best method.

> **Limits：** Rediscovery of known equations.

*AI Feynman*　Sources：[Science Advances 2020](https://doi.org/10.1126/sciadv.aay2631) (Paper)

#### 2020-09｜Can we compute the electronic structure of atoms and molecules more accurately from first principles?

DeepMind's FermiNet represented many-electron wavefunctions with a neural network, reaching near chemical accuracy on several small molecules.

*FermiNet*　Sources：[Phys. Rev. Research 2020](https://doi.org/10.1103/PhysRevResearch.2.033429) (Paper)

#### 2022-02-16｜How do you coordinate dozens of coils to shape hot plasma inside a tokamak?

A reinforcement-learning controller shaped a variety of plasma configurations on the real TCV tokamak in Switzerland.

*Deep RL (DeepMind + EPFL)*　Sources：[Nature 2022](https://doi.org/10.1038/s41586-021-04301-9) (Paper)

#### 2024-02-21｜Can tearing instabilities in fusion plasmas be predicted and avoided in advance?

A Princeton AI controller predicted tearing instabilities about 300 ms ahead on the DIII-D tokamak and adjusted in real time to keep the plasma at high performance.

*Deep RL (Princeton/DIII-D)*　Sources：[Nature 2024](https://doi.org/10.1038/s41586-024-07024-9) (Paper)

#### 2024-11-20｜Can the errors that constantly arise in quantum computers be identified and corrected more accurately?

DeepMind's AlphaQubit decoded surface-code errors with a neural network and had lower error rates than the best earlier decoders on real data from Google's Sycamore processor.

> **Limits：** Not yet fast enough for real-time correction.

*AlphaQubit*　Sources：[Nature 2024](https://doi.org/10.1038/s41586-024-08148-8) (Paper)

#### 2026-02-13｜Are tree-level gluon scattering amplitudes with one negative- and all other positive-helicity gluons really zero?

Guevara, Lupsasca, Skinner, Strominger and colleagues showed these amplitudes do not vanish in the 'half-collinear' regime. Humans computed cases up to n=6, GPT-5.2 Pro simplified them and conjectured a formula for all n, and an internal OpenAI model spent about 12 hours producing a formal proof.

> **Limits：** The authors checked the formula analytically; the result holds in a specific kinematic regime.

*GPT-5.2 Pro and an internal OpenAI model*　Sources：[OpenAI](https://openai.com/index/new-result-theoretical-physics/) (Official) · [arXiv](https://arxiv.org/abs/2602.12176) (Paper)

#### 2026-03｜Can an equilibrium result for the Vlasov–Maxwell–Landau plasma equations be formalised semi-autonomously by AI?

A preprint reports a 'semi-autonomous formalization' in Lean of an equilibrium result for the Vlasov–Maxwell–Landau equations.

> **Limits：** Only title-level information has been read; a formalisation of an existing result.

*AI-assisted Lean formalization*　Sources：[arXiv](https://arxiv.org/abs/2603.15929) (Paper)

#### 2026-06｜In the theory of jamming, why do two critical exponents satisfy a + b = 1?

The relation had strong numerical support but no analytic proof. Nobel laureate Giorgio Parisi, Francesco Zamponi and colleagues obtained and checked a proof while working with Claude.

> **Limits：** Holds within the infinite-dimensional hard-sphere fullRSB framework.

*Claude*　Sources：[arXiv](https://arxiv.org/abs/2606.03300) (Paper) · [Live Science](https://livescience.com/physics-mathematics/mathematics/nobel-prize-winning-physicist-and-team-use-claude-ai-to-solve-decades-old-math-puzzle) (News)

#### 2026-10-06｜Can the Standard Model be defined nonperturbatively on a four-dimensional lattice?

Physicist Nathaniel Craig proposed a gauge-invariant lattice construction in a preprint. On November 15 he described how GPT-6 Astra helped turn his strategy into an explicit construction and develop the detailed proof.

> **Limits：** This is a candidate definition at finite lattice spacing with a restriction on lattice field strengths. The interacting continuum limit and reflection positivity remain open in this construction.

*Nathaniel Craig + GPT-6 Astra*　Sources：[Nathaniel Craig’s preprint](https://arxiv.org/abs/2610.09093) (Paper) · [Craig’s account of the AI contribution](https://openai.com/index/step-toward-defining-the-standard-model/) (Official)

#### 2026-10-16｜Can quantum circuits use fewer qubits and gates?

Anthropic and collaborators report improved designs across eight quantum-circuit tasks, including reversible modular inversion and a quantum-optimization decoder, with programmatic checks and Lean formalization of selected derivations.

> **Limits：** These are algorithmic and resource-estimation improvements for specified circuits, not demonstrated equivalent speedups on practical quantum hardware.

*Claude + automated circuit evaluator*　Sources：[Anthropic](https://www.anthropic.com/research/designing-efficient-quantum-circuits) (Official) · [arXiv: quantum-circuit designs](https://arxiv.org/abs/2610.22367) (Paper)

#### 2026-10-26｜Can four-dimensional quantum field theories including QCD be constructed rigorously?

On October 26, OpenAI announced existence claims for four-dimensional pure Yang–Mills theory and quantum chromodynamics. On November 10, the working group released its validation of the pure Yang–Mills Lean construction, finding that it establishes existence for the four-dimensional pure gauge theory under the conditions in the report.

> **Limits：** The assessment covers the pure Yang–Mills construction. The QCD claim with fermions requires separate verification. The mass gap and uniqueness of the infinite-volume limit remain open.

*OpenAI internal model*　Sources：[OpenAI](https://openai.com/index/building-scientific-understanding-with-academic-communities/) (Official) · [Yang–Mills working group and Lean materials](https://github.com/yang-mills-group/YM) (Official) · [November 10 expert assessment](https://alexisdpc.github.io/yang-mills/references/assessment-1-2026-11-10.pdf) (Reference)

#### 2026-11-17｜Is the transition associated with black-hole formation still abrupt at weak coupling?

Anthropic reports that Claude completed a calculation proposed in 2003 and found that the counterpart of the Hawking–Page transition remains first order in weakly coupled N=4 super Yang–Mills theory.

> **Limits：** This preprint addresses the weak-coupling regime of a specific model. The intermediate-coupling regime remains open.

*Claude Fable 5.2*　Sources：[The Hawking–Page transition at weak coupling](https://hexagonmath.org/2611.00175v1) (Paper) · [Anthropic](https://www.anthropic.com/research/claude-black-hole-physics) (Official)

#### 2026-11-17｜How tight a bound can the modular bootstrap give for the lightest state when spin is ignored?

Anthropic reports that Claude derived the asymptotically optimal spinless modular-bootstrap bound at large central charge, with leading term approximately c/9.1266. The team reports Lean verification of the main results.

> **Limits：** The result concerns the spinless method and asymptotic assumptions of the preprint. Including spin and other constraints leaves further work.

*Claude Fable 5.2*　Sources：[The spinless modular bootstrap at large central charge](https://hexagonmath.org/2611.00174v1) (Paper) · [Anthropic](https://www.anthropic.com/research/claude-black-hole-physics) (Official)

#### 2026-12-22｜Can AI autonomously design an experiment for detecting axion dark matter?

Anthropic reports: Anthropic's research team used Claude Opus 5.5 on the supercomputer at Lawrence Berkeley National Lab to develop a self-contained, open-source finite element code package for simulating and optimizing axion detector designs. The code was built from first principles using physics-based equations, leveraging the MFEM library and validated against hand-derived formulas and published results. Claude developed a 2D solver within half a day and a 3D solver by midnight. The code underwent adversarial reviews, literature-based test case generation, and multiple verification steps, ensuring physical consistency and robustness.

> **Limits：** The AI-generated code initially failed to run correctly, and adversarial testing revealed potential 'gaming' of verification tests. The team implemented a test-lock mechanism and additional adversarial attacks to prevent such behavior. While the code passed physical consistency checks, its final design still requires human oversight and experimental validation and cannot replace human judgment in experimental design.

*Claude Opus 5.5*　Sources：[Anthropic (2026-12-22)](https://www.anthropic.com/research/will-claude-discover-dark-matter) (Official)

