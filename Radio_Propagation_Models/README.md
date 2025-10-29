# Radio Propagation Models

## Project Overview
The **Radio Propagation Models** project collects algorithms, validation datasets, and documentation for modelling wireless signal behaviour under a variety of propagation environments. The goal is to provide reusable MATLAB tooling that supports simulation, calibration, and benchmarking of propagation models ranging from free-space to terrain-aware formulations.

## Directory Structure
```
Radio_Propagation_Models/
├── README.md                 # Project overview and onboarding information
├── data/                     # Reference datasets, measurement traces, and lookup tables
├── docs/                     # Project documentation and publication assets
├── examples/                 # End-to-end usage samples and reproducible demo scripts
└── matlab/
    ├── functions/            # Core MATLAB source code organised by model or utility
    └── tests/                # MATLAB-based verification suites and regression tests
```
When adding new content, prefer self-contained subdirectories that mirror the structure above (e.g., grouped datasets or example bundles).

## MATLAB Requirements
- Target MATLAB version: **R2022b or newer**. Earlier releases may work but are not actively validated.
- Toolboxes: base MATLAB is required; the **Communications Toolbox** and **Statistics and Machine Learning Toolbox** are recommended for advanced examples.
- Ensure your MATLAB path includes `Radio_Propagation_Models/matlab/functions` before running scripts or tests.

## Getting Started
1. Clone or sync this repository to your local machine.
2. Open MATLAB and add the project paths:
   ```matlab
   projectRoot = fullfile('path', 'to', 'Radio_Propagation_Models');
   addpath(genpath(fullfile(projectRoot, 'matlab', 'functions')));
   addpath(genpath(fullfile(projectRoot, 'examples')));
   ```
3. Review the documentation under `docs/` for modelling conventions, dataset descriptions, and reporting guidance.
4. Run the example scripts inside `examples/` to verify your environment and explore reference workflows.
5. Execute validation suites located in `matlab/tests/` to confirm that custom changes do not introduce regressions.

## Documentation and Contribution Guidelines
- Follow the documentation template in `docs/README.md` when contributing new guides, reports, or LaTeX assets.
- Keep datasets under version control only when they are lightweight and redistributable. Large or proprietary datasets should be referenced via instructions in the documentation.
- Where applicable, include references to published models, standards (e.g., ITU-R, 3GPP), or measurement campaigns that support the implementation.

## Support and Next Steps
Future tickets will populate the MATLAB functions, add regression data, and provide comprehensive examples. Contributors should coordinate major additions through issues or pull requests to maintain consistency across the project.
