Gemma 4 Developer Agent: Automated Bug Repair Experiments

An experimental AI software engineering project exploring how Google's Gemma 4 model can assist with bug analysis, code repair proposals, and test-based patch validation.

Overview

This project investigates whether an AI coding agent can analyze software defects, propose code changes, and use test results to evaluate candidate patches.

The experiments distinguish between fixing a known, controlled defect and autonomously discovering unknown bugs in real-world software.

Objectives

- Explore Gemma 4 for software bug analysis and repair.
- Investigate test-driven patch validation.
- Evaluate generated repair proposals against existing tests.
- Document successful experiments, failed patches, and limitations.

Technology Stack

- Python
- Google Gemma 4
- PyTorch
- Hugging Face Transformers
- pytest
- Kaggle GPU environment

Experimental Work

Model Inference

Gemma 4 E4B IT inference was successfully executed in a Kaggle environment using a Tesla T4 GPU.

Test-Based Evaluation

The existing "itsdangerous" test suite completed with 297 passing tests in the recorded experiment.

Passing the existing test suite confirms baseline test execution; it does not independently prove that a generated patch fixes a defect.

Patch Validation

Experiments included a controlled bug-repair scenario and an evaluation of a Gemma-generated patch for a real-world code issue. The real-world patch did not pass its targeted test as generated.

Limitations

- The experiments do not establish that the agent can autonomously discover arbitrary unknown bugs.
- A proposed patch is not considered correct unless supported by relevant test evidence.
- Some repair proposals remained unverified.
- Official competition harness compatibility and scoring must be evaluated separately.

Repository Contents

This repository currently includes the saved Kaggle notebook containing the project experiments and recorded outputs.

Additional source files, tests, evaluation reports, and configuration files may be added as they are recovered and verified.

Reproducibility

The notebook was developed in a Kaggle environment. Reproducing the experiments may require compatible Python dependencies, model access, and GPU resources.

Review the notebook and its dependency requirements before attempting to rerun it.

Disclaimer

This is an experimental research project. Results are limited to the documented experiments and should not be interpreted as proof of general-purpose autonomous software repair.

Author

Aryan
