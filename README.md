
# Unsupervised Learning on Wine Dataset (Clustering + Dimensionality Reduction)

This project applies **K-Means** and **Agglomerative (Hierarchical)** clustering on the `sklearn` **Wine** dataset, with **PCA** and **t‑SNE** for visualization and **Silhouette** for evaluation.

## Files
- `Unsupervised_Clustering_Wine.ipynb` — Colab-ready notebook with end-to-end workflow.
- `Unsupervised_Wine_Report.pdf` — 2-page summary report (dataset, methods, results, deployment plan).
- `README.md` — This file.

## How to Run (Google Colab)
1. Upload the notebook to Google Colab.
2. (If needed) Uncomment the `pip install` lines in the first code cell and run it.
3. Run cells from top to bottom.

## Tech Stack
- Python, NumPy, Pandas, Matplotlib
- scikit-learn (KMeans, AgglomerativeClustering, StandardScaler, PCA, t-SNE)
- SciPy (dendrogram)

## Outline
1. Load & Inspect Data
2. Preprocess (check missing, scale)
3. K-Means (Elbow + Silhouette)
4. Agglomerative (Silhouette + Dendrogram)
5. PCA and t-SNE 2D plots colored by cluster labels
6. Cluster profiles (means in original scale)
7. Evaluation summary
8. Deployment & monitoring discussion

## Reproducibility
- Fixed random seeds where applicable.
- Standardized features before clustering and PCA/t-SNE.

## License
Educational use.
