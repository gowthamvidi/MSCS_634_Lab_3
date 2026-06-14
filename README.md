# MSCS_634_Lab_3

## Clustering Analysis Using K-Means and K-Medoids Algorithms

### Purpose of the Lab

The purpose of this lab was to explore and compare two clustering techniques, K-Means and K-Medoids, using the Wine dataset from the Scikit-Learn library. The objective was to understand how clustering algorithms group similar observations and to evaluate their performance using clustering metrics.

### Methodology

The following steps were performed during this lab:

1. Loaded the Wine dataset from Scikit-Learn.
2. Performed basic data exploration to understand the dataset structure.
3. Standardized the dataset using z-score normalization.
4. Applied K-Means clustering with k = 3.
5. Applied K-Medoids clustering with k = 3.
6. Evaluated clustering performance using:

   * Silhouette Score
   * Adjusted Rand Index (ARI)
7. Visualized the clustering results using scatter plots.
8. Compared the performance of both clustering algorithms.

### Key Insights and Observations

* Both K-Means and K-Medoids successfully grouped the wine samples into clusters.
* The Silhouette Score was used to evaluate cluster separation and cohesion.
* The Adjusted Rand Index (ARI) was used to compare clustering results with the actual wine classes.
* K-Means produced efficient clustering results and achieved a high ARI score.
* K-Medoids was more robust to potential outliers because it uses actual data points as cluster centers.
* The visualizations showed that both algorithms identified meaningful cluster structures within the dataset.

### Challenges Faced

One challenge was selecting and configuring the K-Medoids implementation because some Python libraries were not fully compatible with the development environment. Another challenge was interpreting clustering results since clustering is an unsupervised learning technique and cluster labels do not directly correspond to the original class labels.

### Repository Contents

* `Lab3.ipynb` – Jupyter Notebook containing code, analysis, visualizations, and results.
* `Lab3.docx` – Lab report with explanations, observations, and conclusions.

### Conclusion

This lab demonstrated the practical application of K-Means and K-Medoids clustering algorithms. Both methods were effective in identifying groups within the Wine dataset, and the evaluation metrics provided useful insight into clustering quality. The exercise improved understanding of clustering techniques and their strengths and limitations.
