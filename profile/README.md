# Computational Scientific Machine Learning Lab 🚀

Welcome to the GitHub home of the **CSML Lab** at Rensselaer Polytechnic Institute (RPI), led by Shaowu Pan. We develop numerical and data-driven methods for predictive modeling, inverse problems, and control of physical systems. Our research spans scientific machine learning, dynamical systems, agentic AI, and computational fluid dynamics.

[🌐 Lab Website](https://www.shaowupan.com/) | [📚 Publications](https://www.shaowupan.com/projects.html) | [👥 Lab Members](https://www.shaowupan.com/members.html) | [📧 Contact](mailto:pans2@rpi.edu) | [📍 RPI MANE](https://mane.rpi.edu/) | [🔒 Lab Member Access](https://github.com/csml-rpi/wiki)

---

### 🧬 Our Core Research Pillars

- **Koopman Operators, Prediction & Control**

  - **Phase I (2018)** `Long-Horizon + Jacobian Regularization`
    - [Long-time predictive modeling of nonlinear dynamical systems using neural networks](https://arxiv.org/abs/1805.12547)
  - **Phase II (2020)** `Stability + Time Delay Embedding`
    - [Physics-Informed Probabilistic Learning of Linear Embeddings of Non-linear Dynamics With Guaranteed Stability](https://arxiv.org/abs/1906.03663)
    - [On the Structure of Time-delay Embedding in Linear Models of Non-linear Dynamical Systems](https://arxiv.org/abs/1902.05198)
  - **Phase III (2021)** `Mode Selection`
    - [Sparsity-promoting algorithms for the discovery of informative Koopman invariant subspaces](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/sparsitypromoting-algorithms-for-the-discovery-of-informative-koopmaninvariant-subspaces/F52F03ED181023369A661EF09B57281A)
  - **Phase IV (2024)** `Multiple Attractors + Open-Source Software`
    - [On the lifting and reconstruction of nonlinear systems with multiple invariant sets](https://link.springer.com/article/10.1007/s11071-024-09581-0)
    - [PyKoopman: A Python Package for Data-Driven Approximation of the Koopman Operator](https://joss.theoj.org/papers/10.21105/joss.05881)
  - **Phase V (2025)** `Noise-Robust Koopman and Control`
    - [Learning Noise-Robust Stable Koopman Operator for Control With Hankel DMD](https://arxiv.org/abs/2408.06607), *IEEE Transactions on Control Systems Technology*

- **Scientific Machine Learning for Modeling & Computation**

  - **Phase I (2019)** `CNN Surrogates`
    - [Prediction of Aerodynamic Flow Fields Using Convolutional Neural Networks](https://link.springer.com/article/10.1007/s00466-019-01740-0)
  - **Phase II (2020–2021)** `Physics-Informed Learning + Flow Reconstruction`
    - [Surrogate Modeling for Fluid Flows Based on Physics-Constrained Deep Learning Without Simulation Data](https://arxiv.org/abs/1906.02382)
    - [Stiff-PINN: Physics-Informed Neural Network for Stiff Chemical Kinetics](https://arxiv.org/abs/2011.04520)
    - [Particle reconstruction of volumetric particle image velocimetry with the strategy of machine learning](https://link.springer.com/article/10.1186/s42774-021-00087-6)
  - **Phase III (2024)** `Plasma Equilibria`
    - [Grad–Shafranov equilibria via data-free physics informed neural networks](https://arxiv.org/abs/2311.13491)
  - **Phase IV (2025–2026)** `Neural Operators for Nuclear Systems`
    - [Surrogate modeling of heat transfer under flow fluctuation conditions using Fourier Basis-Deep Operator Network with uncertainty quantification](https://www.sciencedirect.com/science/article/pii/S0149197025002938), *Progress in Nuclear Energy*, 2025
    - [Characterization of DeepONet Performance for Neutron Transport Modeling](https://doi.org/10.1080/00295639.2025.2586955), *Nuclear Science and Engineering*, 2026
    - [Surrogate Modeling for Neutron Transport: A Neural Operator Approach](https://doi.org/10.1080/00295639.2026.2660591), *Nuclear Science and Engineering*, 2026
  - **Phase V (2025–2026)** `PDE Datasets + Generalization + Solver Acceleration`
    - [UniFoil: A Universal Dataset of Airfoils in Transitional and Turbulent Regimes for Subsonic and Transonic Flows](https://openreview.net/forum?id=eQYToljdNs), *NeurIPS*, 2025
    - [MD-PNOP: Equation-Recast Neural Operators for Minimal-Data Extrapolation and PDE Solver Acceleration](https://www.sciencedirect.com/science/article/pii/S0021999126001944), *Journal of Computational Physics*, 2026
    - [How Does Distribution Shift Shape Pretraining Gains in Neural PDE Surrogates?](https://www.shaowupan.com/resources/papers/2026_neurips_rps_distribution_shift_pde.pdf), *NeurIPS Workshop on Representations for the Physical Sciences*, 2026

- **Representation Learning & Model Reduction**

  - **Phase I (2023)** `Mesh-Agnostic Neural Implicit Representations`
    - [Neural Implicit Flow: a mesh-agnostic dimensionality reduction paradigm of spatio-temporal data](https://arxiv.org/abs/2204.03216), *Journal of Machine Learning Research*
  - **Phase II (2025)** `Nonlinear Reduced-Order Models`
    - [Beyond the Kolmogorov Barrier: A Learnable Weighted Hybrid Autoencoder for Model Order Reduction](https://arxiv.org/abs/2410.18148), *Proceedings of the Royal Society A*

- **Flow Physics & Modeling**

  - **Phase I (2014–2015)** `High-Speed CFD / Rarefied Gas`
    - [Numerical investigation of rarefaction effects in the vicinity of a sharp leading edge](https://doi.org/10.1063/1.4902591)
    - [Combustion Heat-Release Effects on Supersonic Compressible Turbulent Boundary Layers](https://doi.org/10.2514/1.J053585)
    - [An extended CFD model to predict the pumping curve in low pressure plasma etch chamber](https://doi.org/10.1063/1.4902752)
  - **Phase II (2017)** `Compressible Turbulence`
    - [The role of bulk viscosity on the decay of compressible, homogeneous, isotropic turbulence](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/role-of-bulk-viscosity-on-the-decay-of-compressible-homogeneous-isotropic-turbulence/96619135BA0A3ACB20EAC44ADF8261D1)
  - **Phase III (2017)** `ML Turbulence Modeling`
    - [Characterizing and improving predictive accuracy in shock-turbulent boundary layer interactions using data-driven models](https://doi.org/10.2514/6.2017-0314)
    - [Augmentation of turbulence models using field inversion and machine learning](https://doi.org/10.2514/6.2017-0993)
  - **Phase IV (2018)** `Data-Driven Closures`
    - [Data-driven Discovery of Closure Models](https://arxiv.org/abs/1803.09318)

- **Agentic AI for Computational Science**

  - **Phase I (2025–2026)** `Agents and Benchmarks for CFD`
    - [Foam-Agent: A Large Language Model-Based Multi-Agent Framework for Automating Computational Fluid Dynamics Workflows](https://www.sciencedirect.com/science/article/pii/S004578252600544X), *Computer Methods in Applied Mechanics and Engineering*, 2026. Earlier version at the *NeurIPS ML4PS Workshop*, 2025.
    - [FoamGPT: Fine-Tuning Large Language Model for Agentic Automation of CFD Simulations with OpenFOAM](https://ml4physicalsciences.github.io/2025/files/NeurIPS_ML4PS_2025_271.pdf), *NeurIPS ML4PS Workshop*, 2025
    - [CFDLLMBench: A Benchmark Suite for Evaluating Large Language Models in Computational Fluid Dynamics](https://data.mlr.press/assets/pdf/v03-13.pdf), *Journal of Data-centric Machine Learning Research*, 2026
  - **Phase II (2025–2026)** `Scientific Tools + Agent Infrastructure`
    - [Code2MCP: Transforming Code Repositories into MCP Services](https://doi.org/10.1145/3770855.3817862), *KDD*, 2026. Earlier version at the *NeurIPS SEA Workshop*, 2025.
    - [Building MCP-Native Hierarchical AI Scientist Ecosystems: A Perspective on Scaling Multi-Agent Scientific Discovery](https://doi.org/10.3389/frai.2026.1820375), *Frontiers in Artificial Intelligence*, 2026
  - **Phase III (2026)** `Adaptive Workflows + Human–Agent Teams`
    - [FlowEvo: Self-Evolving Agents through the Co-Evolution of Workflows and Executable Skills](https://www.shaowupan.com/resources/papers/2026_colm_flowevo.pdf), *COLM*
    - [From Static Templates to Dynamic Runtime Graphs: A Survey of Workflow Optimization for LLM Agents](https://doi.org/10.18653/2026.findings-emnlp.1393), *Findings of EMNLP*
    - [Position: AI Agents in Scientific Teams Should Be Studied as Human-Agent Systems](https://www.shaowupan.com/resources/papers/2026_colm_lm4sci_human_agent_systems.pdf), *COLM Workshop on Language Models for Scientific Discovery*

### 🛠 Tech Stack & Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-5F33FF?style=for-the-badge&logo=google&logoColor=white)
![OpenFOAM](https://img.shields.io/badge/OpenFOAM-005A9C?style=for-the-badge&logo=openfoam&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

### 🌟 Featured Repositories

| Project | Description | Publication |
| :--- | :--- | :--- |
| [**PyKoopman**](https://github.com/dynamicslab/pykoopman) | Python package for data-driven approximation of the Koopman operator. | JOSS 2024 |
| [**Foam-Agent**](https://github.com/csml-rpi/Foam-Agent) | Multi-agent framework for OpenFOAM case setup, execution, and runtime error recovery. | CMAME 2026 |
| [**NIF**](https://github.com/pswpswpsw/nif) | Neural Implicit Flow for mesh-agnostic reduced-order modeling. | JMLR 2023 |
| [**CFDLLMBench**](https://github.com/NLR-Theseus/cfdllmbench) | Benchmarks for CFD knowledge, code generation, and OpenFOAM tasks. | JDMLR 2026 |
| [**FoamGPT**](https://github.com/csml-rpi/FoamGPT) | Language model fine-tuned for OpenFOAM case setup. | NeurIPS ML4PS Workshop 2025 |
| [**UniFoil**](https://github.com/rohitroxkp7/UniFoil) | Airfoil simulations spanning transitional and turbulent flow at subsonic and transonic speeds. | NeurIPS 2025 |
| [**AI-CFD-Scientist**](https://github.com/csml-rpi/AI-CFD-Scientist) | Agent-assisted CFD research workflows for study design, simulation, and analysis. | Preprint |

---

### 🤝 Join Us

- **Prospective lab members:** Learn more about the lab and its research on the [lab website](https://www.shaowupan.com/).
- **Collaborations:** Reach out by [email](mailto:pans2@rpi.edu) or use the relevant project's GitHub issue tracker.
