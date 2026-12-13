## Overview

The application follows a modular architecture consisting of data generation, validation, model training, artifact export and browser-based inference.

## Processing Pipeline

1. Synthetic data is generated using Python.
2. Dataset validation checks schema and permitted values.
3. The Random Forest model is trained.
4. Evaluation metrics are calculated.
5. Fitted decision trees are exported into JSON.
6. JavaScript loads the model artifact.
7. User inputs are processed in the browser.
8. The application displays an estimated examination score.

## Architecture Diagram

```mermaid
flowchart TD
    A[Dataset Generation] --> B[Dataset Validation]
    B --> C[Model Training]
    C --> D[Random Forest Regressor]
    D --> E[Model Export]
    D --> F[Model Evaluation]
    E --> G[JSON Model Artifact]
    F --> H[Metrics Artifact]
    G --> I[JavaScript Inference]
    H --> I
    J[User Inputs] --> I
    I --> K[Prediction Output]
```

## Deployment Architecture

GitHub Pages hosts the static application. Python is used for model training and evaluation, while JavaScript handles inference in the deployed browser application.