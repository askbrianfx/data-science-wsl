# Data Science Development Environment

Python data science development environment with common ML/analytics libraries.

## Setup

```bash
# Install dependencies
poetry install

# Register Jupyter kernel
poetry run python -m ipykernel install --user --name data-science --display-name "Python (data-science)"

# Launch Jupyter Lab
poetry run jupyter lab
```

## Project Structure

```
data-science/
├── notebooks/        # Jupyter notebooks
├── data/
│   ├── raw/         # Raw data files
│   └── processed/   # Processed data files
├── src/             # Source code modules
├── tests/           # Unit tests
└── pyproject.toml   # Poetry configuration
```

## Stack

- **Data:** pandas, numpy
- **Visualization:** matplotlib, seaborn
- **ML:** scikit-learn
- **Development:** jupyterlab, ipykernel
- **Testing:** pytest
- **Code Quality:** black, ruff, mypy
