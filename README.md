# TP4 - Unsupervised Learning: Clustering

## Overview
This practical work focuses on **unsupervised machine learning**, specifically **clustering techniques** applied to a dataset of French cheeses.

## Objectives
- Apply **K-Means clustering** to group similar cheeses
- Use **Hierarchical clustering (CAH)** with Ward's method
- Determine optimal number of clusters using **silhouette analysis**
- Visualize high-dimensional clusters using **PCA (Principal Component Analysis)**
- Compare different clustering approaches
- Interpret clustering results and understand cheese groupings

## Dataset
**File:** `fromage1.txt`
- **29 cheeses** (French varieties)
- **9 numerical features** per cheese:
  - `calories` - Energy content
  - `sodium` - Salt content
  - `calcium` - Calcium level
  - `lipides` - Fat content
  - `retinol` - Vitamin A
  - `folates` - Folate content
  - `proteines` - Protein content
  - `cholesterol` - Cholesterol level
  - `magnesium` - Magnesium content

## Setup Instructions

### 1. Virtual Environment Setup
```powershell
# Navigate to the TP4 directory
cd c:\Users\abbes\Desktop\TP-ML\TP4

# Activate the virtual environment
.\venv\Scripts\Activate.ps1
```

### 2. Launch Jupyter Notebook
```powershell
# Start Jupyter
jupyter notebook
```
Then open `TP4_Clustering.ipynb` in your browser.

### 3. Alternative: Launch JupyterLab
```powershell
# Start JupyterLab (modern interface)
jupyter lab
```

## Notebook Structure

### 1. **Data Loading and Exploration**
   - Load the cheese dataset
   - Display statistical summaries
   - Create pairwise scatter plots
   - Generate correlation heatmap

### 2. **Data Preprocessing**
   - Standardize features using `StandardScaler`
   - Prepare data for clustering algorithms

### 3. **K-Means Clustering**
   - Apply K-Means with different values of k
   - Analyze cluster centers
   - Interpret cluster characteristics

### 4. **Optimal Cluster Selection**
   - Silhouette score analysis for k=2 to k=10
   - Elbow method visualization
   - Select optimal number of clusters

### 5. **Hierarchical Clustering (CAH)**
   - Compute Ward linkage
   - Visualize dendrogram
   - Extract clusters by cutting the dendrogram
   - Compare with K-Means results

### 6. **Comparison Analysis**
   - Cross-tabulation of clustering results
   - Agreement analysis between methods
   - Visualization of differences

### 7. **PCA Visualization**
   - Reduce 9D data to 2D using PCA
   - Visualize clusters in 2D space
   - Analyze explained variance
   - Compare clustering methods visually

### 8. **Feature Importance**
   - Analyze PCA component loadings
   - Identify features driving cluster separation

## Key Concepts

### K-Means Clustering
- **Algorithm:** Partitions data into k clusters by minimizing within-cluster variance
- **Output:** 
  - `labels_` - Cluster assignment for each data point
  - `cluster_centers_` - Centroid of each cluster
  - `inertia_` - Total within-cluster sum of squares

### Silhouette Score
- **Range:** -1 to 1
- **Interpretation:**
  - Close to 1: Well-clustered
  - Close to 0: Overlapping clusters
  - Negative: Misclassified points
- **Purpose:** Choose optimal number of clusters

### Hierarchical Clustering
- **Method:** Ward linkage (minimizes variance within clusters)
- **Output:** Dendrogram showing nested cluster structure
- **Advantage:** No need to specify k beforehand
- **Visualization:** Tree diagram showing merge sequence

### PCA (Principal Component Analysis)
- **Purpose:** Dimensionality reduction for visualization
- **Output:** 
  - Principal components (new axes)
  - Explained variance ratio
  - Component loadings (feature importance)

## Expected Results

1. **Optimal number of clusters:** Determined by highest silhouette score
2. **Cluster interpretation:** 
   - Low-fat/light cheeses (e.g., fresh cheese varieties)
   - High-protein/aged cheeses (e.g., hard cheeses)
   - High-calcium cheeses
3. **Method comparison:** K-Means and hierarchical clustering show similar but not identical groupings
4. **PCA visualization:** First 2 components capture main variance in the data

## Dependencies

All required packages are installed in the virtual environment:
- `numpy` - Numerical computations
- `pandas` - Data manipulation
- `matplotlib` - Plotting
- `seaborn` - Statistical visualizations
- `scikit-learn` - Machine learning algorithms
- `scipy` - Scientific computing (hierarchical clustering)
- `jupyter` - Interactive notebook environment

## Usage Tips

1. **Run cells sequentially** - Each cell builds on previous results
2. **Interpret visualizations** - Look for patterns in scatter plots and dendrograms
3. **Adjust parameters** - Try different values of k to see how clusters change
4. **Compare methods** - Notice similarities and differences between K-Means and hierarchical clustering
5. **Save results** - Use Jupyter's export features to save as PDF or HTML

## Common Tasks

### Change the number of clusters for K-Means:
```python
k = 4  # Try different values
kmeans = KMeans(n_clusters=k, random_state=42)
labels = kmeans.fit_predict(X_scaled)
```

### Adjust dendrogram cut height:
```python
# Cut at specific distance
labels = fcluster(linkage_matrix, t=15, criterion='distance')
```

### Try different linkage methods:
```python
# Instead of 'ward', try 'complete', 'average', or 'single'
linkage_matrix = linkage(X_scaled, method='complete')
```

## Learning Outcomes

After completing this TP, you should be able to:
- ✅ Understand when to use unsupervised learning
- ✅ Apply and interpret K-Means clustering
- ✅ Use silhouette analysis to select optimal k
- ✅ Perform hierarchical clustering and interpret dendrograms
- ✅ Compare different clustering algorithms
- ✅ Use PCA for visualization of high-dimensional data
- ✅ Interpret clustering results in the context of the data

## Troubleshooting

### Issue: Jupyter kernel not found
**Solution:**
```powershell
.\venv\Scripts\Activate.ps1
python -m ipykernel install --user --name=tp4-ml
```

### Issue: Import errors
**Solution:** Ensure virtual environment is activated and packages are installed
```powershell
.\venv\Scripts\Activate.ps1
pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
```

### Issue: Plots not showing
**Solution:** Make sure `%matplotlib inline` is in the first code cell

## Additional Resources

- [Scikit-learn Clustering Documentation](https://scikit-learn.org/stable/modules/clustering.html)
- [Scipy Hierarchical Clustering](https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html)
- [Understanding PCA](https://scikit-learn.org/stable/modules/decomposition.html#pca)
- [Silhouette Analysis](https://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_silhouette_analysis.html)

## Author
Machine Learning Course - TP4

---
**Good luck with your clustering analysis! 🧀📊**
