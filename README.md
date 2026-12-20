# CEBRA for pre-seizure EEG 

## Setup

```bash
uv sync
uv run jupyter lab
```

## Structure

- `ml4neuro-project.ipynb`: main notebook (data, labels, preprocessing, features, PCA / UMAP / t-SNE / CEBRA-Time)
- `data/`: raw EDF and CSV files from Zenodo, downloaded by the notebook (not committed)
- `output/`: cached features and embeddings (not committed)
