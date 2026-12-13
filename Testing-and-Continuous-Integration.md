## Testing Framework

The project uses Pytest for automated testing.

## Test Coverage Areas

- Dataset generation
- Dataset schema validation
- Missing-value rejection
- Model training
- Model export
- Cross-validation metadata
- Batch analysis functionality

## Execute Tests

```bash
pytest -q
```

## Continuous Integration

GitHub Actions automates important project validation tasks.

The configured workflow includes:

1. Dependency installation.
2. Automated testing.
3. Synthetic dataset generation.
4. Dataset validation.
5. Model training.
6. Evaluation artifact generation.
7. Artifact verification.

The workflow is also configured to regenerate and publish model artifacts on pushes to the main branch.

