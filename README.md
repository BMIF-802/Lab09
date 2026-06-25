# BMIF 802 Lab 9: Clustering

## Description

In this lab, you will explore **unsupervised learning** using clustering algorithms. Unlike classification and regression, clustering does not start with a target column that the model is trying to predict. Instead, the goal is to find groups of observations that appear similar to one another.

This lab uses three synthetic medical-style datasets. They are designed to show that different clustering algorithms make different assumptions about what a "cluster" should look like.

The main lab compares:

- **K-means clustering**, which works well when clusters are compact and roughly circular/spherical.
- **Hierarchical clustering**, which builds clusters step by step and can be visualized using a dendrogram.
- **Density-based clustering**, using DBSCAN, which can find irregularly shaped clusters and label some points as noise/outliers.

The bonus section at the end compares two **soft clustering** methods:

- **Fuzzy c-means**, using the `scikit-fuzzy` library.
- **Gaussian mixture models**, using `GaussianMixture` from regular `scikit-learn`.

Soft clustering gives each observation a membership value or probability for each cluster instead of only one hard cluster label.

## Learning objectives

By the end of this lab, you should be able to:

- Explain why clustering is different from supervised learning.
- Prepare numerical data for clustering using scaling.
- Use an elbow plot based on within-cluster sum of squares to choose a possible value of `k`.
- Apply k-means clustering.
- Apply hierarchical clustering and interpret a dendrogram.
- Apply density-based clustering with DBSCAN.
- Compare clustering results using evaluation metrics such as silhouette score, Calinski-Harabasz score, Davies-Bouldin score, and adjusted Rand index.
- Recognize that no clustering algorithm is best for every dataset.
- As a bonus, apply fuzzy c-means using `scikit-fuzzy`.
- As a bonus, apply Gaussian mixture models using `scikit-learn`.
- As a bonus, visualize soft cluster memberships/probabilities and identify observations with uncertain cluster assignment.

## Packages used

This lab uses:

```bash
pip install numpy pandas matplotlib scikit-learn scipy scikit-fuzzy
```

The package is installed with the name `scikit-fuzzy`, but it is imported in Python as:

```python
import skfuzzy as fuzz
```

If you are using the BMIF 802 course environment, most of these packages may already be installed. `scikit-fuzzy` may need to be installed separately.

## Checklist

Work through the notebook and try to complete the following:

- [ ] Load each dataset.
- [ ] Identify which columns should not be used as clustering features.
- [ ] Scale the numerical features before clustering.
- [ ] Make a scatter plot of each dataset.
- [ ] Use an elbow plot to investigate possible values of `k` for k-means.
- [ ] Fit k-means clustering.
- [ ] Fit hierarchical clustering.
- [ ] Create and interpret a dendrogram.
- [ ] Fit DBSCAN clustering.
- [ ] Compare the main clustering algorithms using clustering evaluation metrics.
- [ ] Write down which algorithm seemed most appropriate for each dataset and why.
- [ ] Bonus: fit fuzzy c-means clustering using `scikit-fuzzy`.
- [ ] Bonus: fit a Gaussian mixture model using `scikit-learn`.
- [ ] Bonus: visualize and compare the soft cluster memberships/probabilities.
