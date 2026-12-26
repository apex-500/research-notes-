# Research notes

What does a model need to predict to make good decisions? The first ten papers trace that question from compressed visual observations to robot actions. The second set explores how to generate actions, bound learning errors and account for information.

[Week 1](#week-1) · [Week 2](#week-2) · [Topics](#topics) · [Paper template](templates/paper.md) · [Weekly review](templates/weekly-review.md)

Paper titles open the original sources. **Notes** opens a study page with a question, an exercise and a related paper. **Planned** marks a reading prompt, **Reading** marks work in progress and **Reviewed** marks a completed note. Code links appear when an implementation is available.

## Week 1

**World models** · How does a change in the prediction objective affect planning and task completion?

| # | Paper | Venue / year | Focus | Notes | Code | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 001 | [World Models](https://arxiv.org/abs/1803.10122) | arXiv 2018 | Latent dynamics | [Notes](world-models/001-world-models/README.md) | — | Planned |
| 002 | [PETS · Probabilistic ensembles and trajectory sampling](https://arxiv.org/abs/1805.12114) | NeurIPS 2018 | Uncertainty | [Notes](world-models/002-pets/README.md) | — | Planned |
| 003 | [PlaNet · Planning from pixels](https://proceedings.mlr.press/v97/hafner19a.html) | ICML 2019 | Latent planning | [Notes](world-models/003-planet/README.md) | — | Planned |
| 004 | [Dreamer · Learning behavior in imagination](https://arxiv.org/abs/1912.01603) | ICLR 2020 | Actor–critic | [Notes](world-models/004-dreamer/README.md) | — | Planned |
| 005 | [DreamerV3 · Control across domains](https://doi.org/10.1038/s41586-025-08744-2) | Nature 2025 | Scaling | [Notes](world-models/005-dreamerv3/README.md) | — | Planned |
| 006 | [The Value Equivalence Principle for Model-Based Reinforcement Learning](https://arxiv.org/abs/2011.03506) | NeurIPS 2020 | Model objectives | [Notes](world-models/006-value-equivalence/README.md) | — | Planned |
| 007 | [An Optimal Tightness Bound for the Simulation Lemma](https://arxiv.org/abs/2406.16249) | RLC 2024 | Error bounds | [Notes](world-models/007-simulation-lemma/README.md) | — | Planned |
| 008 | [DINO-WM · Zero-shot planning with visual features](https://arxiv.org/abs/2411.04983) | ICLR 2025 | Visual planning | [Notes](world-models/008-dino-wm/README.md) | — | Planned |
| 009 | [DreamZero · World action models as zero-shot policies](https://arxiv.org/abs/2602.15922) | arXiv 2026 | World action models | [Notes](world-models/009-dreamzero/README.md) | — | Planned |
| 010 | [CAG · Completion-aware guidance](https://arxiv.org/abs/2610.01559) | arXiv 2026 | Task completion | [Notes](world-models/010-completion-aware-guidance/README.md) | — | Planned |

## Week 2

**Generative models, control, learning theory and quantum information** · Provisional reading order.

| # | Paper | Venue / year | Focus | Notes | Code | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 011 | [Classifier-Free Diffusion Guidance](https://arxiv.org/abs/2207.12598) | arXiv 2022 | Diffusion | [Notes](generative-models/011-classifier-free-guidance/README.md) | — | Planned |
| 012 | [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747) | ICLR 2023 | Flow matching | [Notes](generative-models/012-flow-matching/README.md) | — | Planned |
| 013 | [Diffusion Policy · Visuomotor control via action diffusion](https://arxiv.org/abs/2303.04137) | RSS 2023 | Imitation learning | [Notes](generative-models/013-diffusion-policy/README.md) | — | Planned |
| 014 | [ACT · Action chunking for bimanual manipulation](https://arxiv.org/abs/2304.13705) | RSS 2023 | Action chunking | [Notes](reinforcement-learning/014-act/README.md) | — | Planned |
| 015 | [MBPO · When to trust a learned model](https://arxiv.org/abs/1906.08253) | NeurIPS 2019 | Model rollouts | [Notes](reinforcement-learning/015-mbpo/README.md) | — | Planned |
| 016 | [TD-MPC2 · Scalable world models for continuous control](https://arxiv.org/abs/2310.16828) | ICLR 2024 | Continuous control | [Notes](reinforcement-learning/016-td-mpc2/README.md) | — | Planned |
| 017 | [Train faster, generalize better · Stability of SGD](https://proceedings.mlr.press/v48/hardt16.html) | ICML 2016 | Stability | [Notes](learning-theory/017-sgd-stability/README.md) | — | Planned |
| 018 | [Information-theoretic analysis of generalization capability of learning algorithms](https://arxiv.org/abs/1705.07809) | NeurIPS 2017 | Generalization | [Notes](information-theory/018-information-generalization/README.md) | — | Planned |
| 019 | [Superdense coding · Sending two bits with one qubit](https://doi.org/10.1103/PhysRevLett.69.2881) | Phys. Rev. Lett. 1992 | Entanglement | [Notes](quantum-information/019-superdense-coding/README.md) | — | Planned |
| 020 | [Quantum teleportation · Transmitting an unknown state](https://doi.org/10.1103/PhysRevLett.70.1895) | Phys. Rev. Lett. 1993 | Teleportation | [Notes](quantum-information/020-teleportation/README.md) | — | Planned |

## Topics

- [World Models](world-models/README.md)
- [Reinforcement Learning](reinforcement-learning/README.md)
- [Generative Models](generative-models/README.md)
- [Learning Theory](learning-theory/README.md)
- [Stochastic Optimization](stochastic-optimization/README.md)
- [Information Theory](information-theory/README.md)
- [Quantum Information](quantum-information/README.md)
- [Scientific Machine Learning](scientific-machine-learning/README.md)
- [Mathematical Foundations](mathematical-foundations/README.md)

## Reading method

Each [PIMIM note](templates/paper.md) covers the **Problem**, the central **Idea**, the **Mathematics**, the **Implementation** and **My Thoughts**. The aim is to reconstruct one important argument or algorithm and identify a case where it might fail.

Paper numbers stay fixed across topics. A [weekly review](templates/weekly-review.md) compares methods and records a question to test next.
