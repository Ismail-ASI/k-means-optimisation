# K-Means Optimisation

Comparative study of the standard K-Means clustering algorithm against an optimised
variant, evaluated on three real-world datasets.

## Objective

Standard K-Means is sensitive to centroid initialisation and requires the number of
clusters `k` to be fixed in advance. This project implements a baseline version and an
optimised version, then compares them on convergence speed, stability across runs, and
clustering quality.

## Repository structure

```
k-means-optimisation/
├── kmeans_basique_final.ipynb     # Baseline K-Means implementation
├── kmeans_optimise_final.ipynb    # Optimised K-Means implementation
├── Mall_Customers.csv             # Mall customer segmentation dataset
├── CC GENERAL.csv                 # Credit card holder behaviour dataset
└── winequality-red.csv            # Red wine physicochemical dataset
```

## Datasets

| Dataset | Rows | Description |
|---|---|---|
| `Mall_Customers.csv` | 200 | Age, annual income and spending score of mall customers |
| `CC GENERAL.csv` | ~8 950 | Credit card usage behaviour over 6 months |
| `winequality-red.csv` | 1 599 | Physicochemical properties of red wine samples |

## Methodology

1. **Preprocessing** — handling of missing values, removal of non-numeric identifiers,
   and feature standardisation with `StandardScaler`.
2. **Choosing k** — the elbow method (inertia) and the silhouette score.
3. **Baseline clustering** — K-Means with random initialisation.
4. **Optimised clustering** — improved initialisation and parameter tuning.
5. **Evaluation** — inertia, silhouette score, Davies-Bouldin index, number of
   iterations to convergence, and execution time.
6. **Visualisation** — 2D projection of the clusters via PCA.

## Requirements

```
python >= 3.9
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

Install them with:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## Usage

```bash
git clone https://github.com/Ismail-ASI/k-means-optimisation.git
cd k-means-optimisation
jupyter notebook
```

Open `kmeans_basique_final.ipynb` first to establish the baseline, then
`kmeans_optimise_final.ipynb` for the optimised version.

## Results

| Dataset | Metric | Baseline | Optimised |
|---|---|---|---|
| Mall Customers | Silhouette | — | — |
| CC General | Silhouette | — | — |
| Wine Quality | Silhouette | — | — |

## Author

**Ismail ASI** — [@Ismail-ASI](https://github.com/Ismail-ASI)

## Licence

MIT
