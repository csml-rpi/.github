# Autonomous Computational Science & Engineering Lab

Led by [Shaowu Pan](https://www.shaowupan.com/) at Rensselaer Polytechnic Institute (RPI), our group develops numerical methods, generative physics models, and human-AI agentic workflows for simulation, inverse problems, and control of complex physical systems on high-performance computing clusters.

[Lab Website](https://www.shaowupan.com/) | [Publications](https://www.shaowupan.com/projects.html) | [Lab Members](https://www.shaowupan.com/members.html) | [Outreach & Software](https://www.shaowupan.com/outreach.html) | [Contact](mailto:pans2@rpi.edu) | [RPI MANE](https://mane.rpi.edu/)

## Featured repositories

| Project | Description |
| :--- | :--- |
| [**Foam-Agent**](https://github.com/csml-rpi/Foam-Agent) | Multi-agent framework for OpenFOAM case setup, execution, and runtime error recovery (*CMAME*, 2026). |
| [**AI-CFD-Scientist**](https://github.com/csml-rpi/AI-CFD-Scientist) | End-to-end agentic CFD research workflows for study design, OpenFOAM simulation, and cross-case analysis. |
| [**FoamGPT**](https://github.com/csml-rpi/FoamGPT) | Fine-tuned open-weight language models and curated OpenFOAM instruction datasets for agentic CFD workflows. |
| [**CFDLLMBench**](https://github.com/NLR-Theseus/cfdllmbench) | Benchmark suite for CFD domain knowledge, code generation, and OpenFOAM simulation setup (*JDMLR*, 2026). |
| [**Deep AE with SVD Convergence**](https://github.com/csml-rpi/deep-ae-with-svd-convergence) | Learnable weighted hybrid autoencoders with SVD convergence for fluid dynamics model reduction (*Proc. R. Soc. A*, 2025). |
| [**DiagramBank**](https://github.com/csml-rpi/DiagramBank) | Dataset of scientific diagram design exemplars with paper metadata for retrieval-augmented generation. |
| [**PyKoopman**](https://github.com/dynamicslab/pykoopman) | Python package for data-driven approximation of the Koopman operator (*JOSS*, 2024). |
| [**NIF**](https://github.com/pswpswpsw/nif) | Neural Implicit Flow for mesh-agnostic dimensionality reduction of spatio-temporal data (*JMLR*, 2023). |

## Core research areas

- **[Agentic AI for Computational Science](https://www.shaowupan.com/projects.html?topic=agents#publications)**

  - `CFD Agents & Domain Models`
    - [Foam-Agent: A Large Language Model-Based Multi-Agent Framework for Automating Computational Fluid Dynamics Workflows](https://www.sciencedirect.com/science/article/pii/S004578252600544X) (*CMAME*, 2026)
    - [CFDLLMBench: A Benchmark Suite for Evaluating Large Language Models in Computational Fluid Dynamics](https://data.mlr.press/assets/pdf/v03-13.pdf) (*JDMLR*, 2026)
    - [FoamGPT: Fine-Tuning Large Language Model for Agentic Automation of CFD Simulations with OpenFOAM](https://www.shaowupan.com/resources/papers/2025_neurips_ml4ps_foamgpt.pdf) (*NeurIPS ML4PS*, 2025)
  - `Tool Protocols & Self-Evolving Workflows`
    - [Code2MCP: Transforming Code Repositories into MCP Services](https://doi.org/10.1145/3770855.3817862) (*KDD*, 2026)
    - [FlowEvo: Self-Evolving Agents through the Co-Evolution of Workflows and Executable Skills](https://www.shaowupan.com/resources/papers/2026_colm_flowevo.pdf) (*COLM*, 2026)
    - [From Static Templates to Dynamic Runtime Graphs: A Survey of Workflow Optimization for LLM Agents](https://doi.org/10.18653/2026.findings-emnlp.1393) (*EMNLP Findings*, 2026)
  - `Autonomous Discovery & Human-Agent Systems`
    - [Autonomous Scientific Discovery: Towards the Next Paradigm of Scientific Research](https://www.the-innovation.org/article/doi/10.59717/j.tirv.2026.100027) (*The Innovation Reviews*, 2026)
    - [Position: AI Agents in Scientific Teams Should Be Studied as Human-Agent Systems](https://www.shaowupan.com/resources/papers/2026_colm_lm4sci_human_agent_systems.pdf) (*COLM LM4Sci*, 2026)
    - [Building MCP-Native Hierarchical AI Scientist Ecosystems: A Perspective on Scaling Multi-Agent Scientific Discovery](https://doi.org/10.3389/frai.2026.1820375) (*Frontiers in AI*, 2026)

- **[Scientific Machine Learning for Modeling & Computation](https://www.shaowupan.com/projects.html?topic=solutions#publications)**

  - `Neural Operators, Datasets & Solver Acceleration`
    - [How Does Distribution Shift Shape Pretraining Gains in Neural PDE Surrogates?](https://www.shaowupan.com/resources/papers/2026_neurips_rps_distribution_shift_pde.pdf) (*NeurIPS RPS*, 2026)
    - [MD-PNOP: Equation-Recast Neural Operators for Minimal-Data Extrapolation and PDE Solver Acceleration](https://www.sciencedirect.com/science/article/pii/S0021999126001944) (*J. Comput. Phys.*, 2026)
    - [Surrogate Modeling for Neutron Transport: A Neural Operator Approach](https://doi.org/10.1080/00295639.2026.2660591) (*Nucl. Sci. Eng.*, 2026)
    - [Characterization of DeepONet Performance for Neutron Transport Modeling](https://doi.org/10.1080/00295639.2025.2586955) (*Nucl. Sci. Eng.*, 2026)
    - [UniFoil: A Universal Dataset of Airfoils in Transitional and Turbulent Regimes for Subsonic and Transonic Flows](https://openreview.net/pdf?id=eQYToljdNs) (*NeurIPS*, 2025)
    - [Surrogate modeling of heat transfer under flow fluctuation conditions using Fourier Basis-Deep Operator Network with uncertainty quantification](https://www.sciencedirect.com/science/article/pii/S0149197025002938) (*Prog. Nucl. Energy*, 2025)
  - `Physics-Informed Learning & Inverse Reconstruction`
    - [Grad-Shafranov equilibria via data-free physics informed neural networks](https://pubs.aip.org/aip/pop/article/31/3/032510/3278910) (*Phys. Plasmas*, 2024)
    - [Stiff-PINN: Physics-Informed Neural Network for Stiff Chemical Kinetics](https://pubs.acs.org/doi/full/10.1021/acs.jpca.1c05102) (*J. Phys. Chem. A*, 2021)
    - [Particle reconstruction of volumetric particle image velocimetry with the strategy of machine learning](https://aia.springeropen.com/articles/10.1186/s42774-021-00087-6) (*Adv. Aerodyn.*, 2021)
    - [Surrogate Modeling for Fluid Flows Based on Physics-Constrained Deep Learning Without Simulation Data](https://doi.org/10.1016/j.cma.2019.112732) (*CMAME*, 2020)
  - `Surrogate Modeling, Closures & Dynamical Prediction`
    - [Prediction of Aerodynamic Flow Fields Using Convolutional Neural Networks](https://rdcu.be/bGzuh) (*Comput. Mech.*, 2019)
    - [Long-time predictive modeling of nonlinear dynamical systems using neural networks](https://doi.org/10.1155/2018/4801012) (*Complexity*, 2018)
    - [Data-driven Discovery of Closure Models](https://doi.org/10.1137/18M1177263) (*SIADS*, 2018)
    - [Augmentation of turbulence models using field inversion and machine learning](https://doi.org/10.2514/6.2017-0993) (*AIAA*, 2017)

- **[Koopman Operators, Prediction & Control](https://www.shaowupan.com/projects.html?topic=dynamics#publications)**

  - [Learning Noise-Robust Stable Koopman Operator for Control With Hankel DMD](https://ieeexplore.ieee.org/abstract/document/11142534) (*IEEE TCST*, 2025)
  - [On the lifting and reconstruction of nonlinear systems with multiple invariant sets](https://link.springer.com/article/10.1007/s11071-024-09581-0) (*Nonlinear Dyn.*, 2024)
  - [PyKoopman: A Python Package for Data-Driven Approximation of the Koopman Operator](https://joss.theoj.org/papers/10.21105/joss.05881) (*JOSS*, 2024)
  - [Sparsity-promoting algorithms for the discovery of informative Koopman invariant subspaces](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/sparsitypromoting-algorithms-for-the-discovery-of-informative-koopmaninvariant-subspaces/F52F03ED181023369A661EF09B57281A) (*J. Fluid Mech.*, 2021)
  - [On the Structure of Time-delay Embedding in Linear Models of Non-linear Dynamical Systems](https://doi.org/10.1063/5.0010886) (*Chaos*, 2020)
  - [Physics-Informed Probabilistic Learning of Linear Embeddings of Non-linear Dynamics With Guaranteed Stability](https://doi.org/10.1137/19M1267246) (*SIADS*, 2020)

- **[Representation Learning & Model Reduction](https://www.shaowupan.com/projects.html?topic=reconstruction#publications)**

  - [Beyond the Kolmogorov Barrier: A Learnable Weighted Hybrid Autoencoder for Model Order Reduction](https://doi.org/10.1098/rspa.2025.0159) (*Proc. R. Soc. A*, 2025)
  - [Neural Implicit Flow: a mesh-agnostic dimensionality reduction paradigm of spatio-temporal data](https://www.jmlr.org/papers/volume24/22-0365/22-0365.pdf) (*JMLR*, 2023)

- **[Flow Physics & Modeling](https://www.shaowupan.com/projects.html?topic=fluids#publications)**

  - [The role of bulk viscosity on the decay of compressible, homogeneous, isotropic turbulence](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/role-of-bulk-viscosity-on-the-decay-of-compressible-homogeneous-isotropic-turbulence/96619135BA0A3ACB20EAC44ADF8261D1) (*J. Fluid Mech.*, 2017)
  - [Characterizing and improving predictive accuracy in shock-turbulent boundary layer interactions using data-driven models](https://doi.org/10.2514/6.2017-0314) (*AIAA*, 2017)
  - [Combustion Heat-Release Effects on Supersonic Compressible Turbulent Boundary Layers](https://doi.org/10.2514/1.J053585) (*AIAA J.*, 2015)
  - [Numerical investigation of rarefaction effects in the vicinity of a sharp leading edge](https://doi.org/10.1063/1.4902591) (*AIP Conf. Proc.*, 2014)
  - [An extended CFD model to predict the pumping curve in low pressure plasma etch chamber](https://doi.org/10.1063/1.4902752) (*AIP Conf. Proc.*, 2014)

## Software stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-5F33FF?style=for-the-badge&logo=google&logoColor=white)
![OpenFOAM](https://img.shields.io/badge/OpenFOAM-005A9C?style=for-the-badge&logo=openfoam&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## Join & collaborate

Prospective students and postdocs can learn more on the [lab website](https://www.shaowupan.com/). For research collaborations, reach out by [email](mailto:pans2@rpi.edu) or open an issue on the relevant repository.
