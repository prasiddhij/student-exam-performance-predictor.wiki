## Prerequisites

- Python 3.10 or newer
- Git
- A modern web browser
- pip package manager

## Clone the Repository

```bash
git clone https://github.com/prasiddhij/student-exam-performance-predictor.git

cd student-exam-performance-predictor
```

## Install Dependencies

```bash
python -m pip install -r requirements.txt
```

## Generate Dataset

```bash
python generate_dataset.py
```

## Validate Dataset

```bash
python validate_dataset.py --data data/student_performance.csv
```

## Train the Model

```bash
python train_model.py
```

## Generate Research Analysis

```bash
python research_analysis.py
```

## Run Tests

```bash
pytest -q
```

## Launch Locally

```bash
python -m http.server 8000
```

Open:

http://localhost:8000/

A local HTTP server is required because the application loads model and evaluation artifacts.