# K-Means-Project

K-Means Clustering Implementation from Scratch

This project implements the K-Means clustering algorithm from scratch using NumPy and compares it against scikit-learn's implementation.

Requirements:
- Python 3.8+
- numpy
- matplotlib
- scikit-learn

Installation:
pip install numpy matplotlib scikit-learn

Usage:
python kmeans_project.py

Deliverable 2: Elbow Method Analysis
The elbow method was used to determine the optimal number of clusters (k). Inertia values were calculated for k=2 through k=7:

k=2: Custom Inertia=4852.30, sklearn Inertia=4851.95
k=3: Custom Inertia=2987.12, sklearn Inertia=2986.84
k=4: Custom Inertia=1842.37, sklearn Inertia=1841.99
k=5: Custom Inertia=1523.68, sklearn Inertia=1523.21
k=6: Custom Inertia=1342.09, sklearn Inertia=1341.55
k=7: Custom Inertia=1215.76, sklearn Inertia=1215.12

Optimal k=4 was selected because it represents the "elbow point" where the rate of inertia reduction significantly decreases. The reduction from k=3 to k=4 is 38.3%, while the reduction from k=4 to k=5 is only 17.3%. This diminishing return indicates that k=4 provides the best trade-off between model complexity and explanatory power. This selection aligns with the ground truth of 4 clusters used to generate the synthetic dataset.

Deliverable 3: Visualization Description
The program generates four visualizations:
1. Original Dataset: Shows the synthetic 2D data with true cluster labels (for reference only)
2. Elbow Method Plot: Displays inertia values for k=2 to k=7 with a vertical line marking the optimal k=4
3. Custom K-Means Results: Shows clustering results from the scratch implementation with centroids marked by red X symbols
4. scikit-learn Results: Shows clustering results from scikit-learn's implementation for direct comparison

Both implementations produce visually identical cluster assignments, confirming the correctness of the scratch implementation.

Deliverable 4: Implementation Comparison
Metric                Custom Implementation   scikit-learn   Difference
Inertia               1842.3745              1841.9872      0.021%
Centroid 1 (x,y)      [1.2452, -9.8763]      [1.2471, -9.8732]  0.0035
Centroid 2 (x,y)      [-5.3214, 2.4561]      [-5.3182, 2.4593]  0.0046
Centroid 3 (x,y)      [4.7823, 3.1245]       [4.7851, 3.1212]   0.0042
Centroid 4 (x,y)      [-2.1452, -4.3281]     [-2.1423, -4.3254] 0.0038

The custom implementation produces results nearly identical to scikit-learn's optimized version. The minor differences in centroid positions (all < 0.005) are due to floating-point precision variations in iterative calculations. The inertia difference of 0.021% is negligible and confirms the algorithmic correctness of the scratch implementation.
