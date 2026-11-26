# Privacy-Preserving Federated Swarm Intelligence

A decentralized and privacy-preserving machine learning framework that enables multiple simulated edge devices to collaboratively train deep learning models without sharing their raw data.

## Project Overview

This project explores the integration of Federated Learning, Fully Homomorphic Encryption (FHE), Differential Privacy (DP), and swarm intelligence techniques to improve privacy and security in distributed machine learning.

Fashion-MNIST is used as the experimental dataset to evaluate the framework under IID and Non-IID data distributions.

## Key Features

- **Federated Learning:** Distributed model training across simulated clients.
- **Fully Homomorphic Encryption:** CKKS-based encrypted model-update aggregation using TenSEAL.
- **Differential Privacy:** Investigation of client-level DP and example-level DP-SGD.
- **Non-IID Learning:** Evaluation under heterogeneous client data distributions.
- **Model Evaluation:** Accuracy, loss, Macro F1, Weighted F1, and other performance metrics.
- **Security Evaluation:** Planned investigation of malicious clients and robust aggregation.
- **Performance Benchmarking:** Evaluation of computational overhead, encryption costs, and communication costs.

## Technology Stack

- Python
- PyTorch
- Torchvision
- TenSEAL
- Opacus
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Pytest
- Docker

## Project Status

| Component | Status |
|---|---|
| Federated Learning baseline | Implemented |
| CKKS Homomorphic Encryption | Implemented and tested |
| Differential Privacy | In progress |
| Model compression | Planned |
| Byzantine attack detection | Planned |
| Docker-based edge simulation | Planned |
| Dashboard and final benchmarking | Planned |

## Dataset

Fashion-MNIST is used for experimental evaluation. The dataset is downloaded through the project data-loading pipeline and is not included in this repository.

## Reproducibility

The project aims to provide reproducible experiments, documented configurations, automated tests, and evaluation results.

## Disclaimer

This is an academic research and development project. Experimental results should not be interpreted as proof of complete privacy or security against every possible attack.
