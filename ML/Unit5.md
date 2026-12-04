# Unit 5

## Question 1: Explain K-Means Clustering Algorithm with Example. (6 Marks)

K-Means is an unsupervised machine learning algorithm used to divide a dataset into K clusters based on similarity between data points.

**Steps of K-Means Algorithm**

1. Select the number of clusters K.
2. Randomly initialize K centroids.
3. Calculate the distance between each data point and all centroids.
4. Assign each data point to its nearest centroid.
5. Recalculate the centroid of each cluster by taking the mean of its data points.
6. Repeat the assignment and centroid calculation until the centroids no longer change significantly.

**Example**

Consider six data points:

A(2,3), B(4,7), C(3,5), D(6,9), E(8,6), F(7,8).

Let K = 2, with initial centroids (2,3) and (8,6).

- Calculate the Euclidean distance of each point from both centroids.
- Assign each point to its nearest centroid.
- Calculate new centroids using the mean of the points in each cluster.
- Repeat until cluster assignments become stable.

**Applications**

- Customer segmentation.
- Document clustering.
- Image segmentation.
- Grouping similar products.
- Pattern recognition.

Conclusion: K-Means forms clusters by repeatedly assigning points to the nearest centroid and updating the centroids.

---

## Question 2: Explain K-Medoids Clustering Algorithm. Why is K-Medoids Used? (6 Marks)

K-Medoids is an unsupervised clustering algorithm that divides data into K clusters using actual data points as cluster centers. These representative points are called medoids.

**Working of K-Medoids**

1. Select the number of clusters K.
2. Choose K data points randomly as initial medoids.
3. Assign every remaining data point to its nearest medoid.
4. Calculate the total distance between points and their respective medoids.
5. Replace a medoid with another data point if it reduces the total clustering cost.
6. Repeat until no replacement improves the clustering result.

**Why K-Medoids is Used**

- It is less sensitive to outliers than K-Means.
- It uses actual data points as cluster centers.
- It can work with different distance measures.
- It is suitable for datasets containing noise.

**K-Means vs K-Medoids**

- K-Means uses the mean of data points as the cluster center.
  K-Medoids uses an actual data point as the cluster center.
- K-Means is sensitive to outliers.
  K-Medoids is more robust to outliers.
- K-Means generally uses squared Euclidean distance.
  K-Medoids can use different distance measures.
- K-Means is generally faster on large datasets.
  K-Medoids can be more computationally expensive.

Conclusion: K-Medoids is useful when datasets contain outliers because its cluster centers are actual data points.

---

## Question 3: Explain Hierarchical Clustering with Agglomerative Method and Dendrogram. (6 Marks)

Hierarchical clustering is an unsupervised learning technique that groups similar data points into a hierarchy of clusters.

It represents clusters in a tree-like structure called a dendrogram.

**Types of Hierarchical Clustering**

1. **Agglomerative Clustering (Bottom-Up):**
   - Initially, every data point is treated as an individual cluster.
   - Find the two closest clusters.
   - Merge them into a single cluster.
   - Repeat until all points form one cluster or the required number of clusters is obtained.

2. **Divisive Clustering (Top-Down):**
   - Initially, all data points belong to one cluster.
   - Divide the cluster into smaller clusters.
   - Continue splitting until the required clusters are obtained.

**Dendrogram**

A dendrogram is a tree-like diagram used to represent the merging or splitting of clusters.

- Each leaf represents an individual data point.
- Branches represent merged clusters.
- Height represents the distance at which clusters are merged.
- A horizontal cut can be used to select the required number of clusters.

**Applications**

- Document grouping.
- Customer segmentation.
- Biological classification.
- Social network analysis.

Conclusion: Hierarchical clustering creates a hierarchy of clusters, while a dendrogram visually represents their relationships.

---

## Question 4: Explain Density-Based Clustering with Reference to DBSCAN, OPTICS and DENCLUE. (6 Marks)

Density-based clustering groups data points based on the density of nearby points. It can identify clusters of arbitrary shapes and detect noise or outliers.

**1. DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**

- Groups points that have a sufficient number of nearby points.
- Uses two parameters: Epsilon (Eps) and MinPts.
- Identifies core points, border points and noise points.
- Does not require the number of clusters in advance.

**Important DBSCAN Terms**

1. Core Point: A point having at least MinPts points within its Eps neighborhood.
2. Border Point: A point within the neighborhood of a core point but having fewer than MinPts neighbors itself.
3. Noise Point: A point that does not belong to any cluster.
4. Eps (ε): Maximum neighborhood distance.
5. MinPts: Minimum number of points required to form a dense region.
6. Reachability: A point is density-reachable from another point if it can be reached through a sequence of density-connected points, following DBSCAN's neighborhood rules.
7. Density-Connected: Two points are density-connected if both are density-reachable from a common point.

**2. OPTICS (Ordering Points To Identify the Clustering Structure)**

- Identifies clusters with different density levels.
- Produces an ordering of points based on density reachability.
- Uses core distance and reachability distance.
- Helps identify complex clustering structures.

**3. DENCLUE (DENsity-based CLUstEring)**

- Uses mathematical density functions to identify clusters.
- Estimates data density using influence functions.
- Finds density attractors where density is locally maximum.
- Groups points around these attractors.

Conclusion: Density-based algorithms identify clusters using data density and are useful for discovering irregularly shaped clusters and handling noise.

---

## Question 5: Explain Outlier Analysis and Isolation Forest Model. (6 Marks)

**Outlier Analysis**

Outlier analysis is the process of identifying data points that differ significantly from the majority of observations in a dataset.

Such unusual data points are called outliers.

**Types of Outliers**

1. Global Outlier: A data point that differs significantly from the entire dataset.
2. Contextual Outlier: A data point that is unusual in a particular context.
3. Collective Outlier: A group of data points that is abnormal when considered together.

**Importance and Applications**

- Fraud detection in banking.
- Detecting network intrusions.
- Identifying faulty sensors.
- Medical anomaly detection.
- Finding errors in datasets.

**Isolation Forest**

Isolation Forest is an anomaly detection algorithm that identifies outliers by isolating data points using randomly selected features and split values.

**Working**

1. Select a random sample of data.
2. Randomly select a feature.
3. Select a random split value for that feature.
4. Divide the data into smaller groups.
5. Repeat the splitting process until individual points are isolated or a stopping condition is reached.
6. Calculate the average path length required to isolate each point.
7. Points isolated in fewer splits are more likely to be outliers.

**Advantages**

- Efficient for large datasets.
- Works well with high-dimensional data.
- Does not require labeled training data.
- Suitable for anomaly detection.

Conclusion: Outlier analysis detects abnormal observations, while Isolation Forest identifies anomalies by measuring how easily data points can be isolated.

---

## Question 6: Explain Methods Used for Evaluating Clustering Quality. Differentiate Between Intrinsic and Extrinsic Evaluation. (6 Marks)

Clustering evaluation measures how effectively a clustering algorithm groups similar data points and separates dissimilar points.

**1. Intrinsic Evaluation**

Intrinsic evaluation measures clustering quality using only the dataset and the generated clusters, without requiring actual class labels.

Methods:

- **Silhouette Score:** Measures how similar a point is to its own cluster compared to other clusters. Higher values indicate better clustering.
- **Davies-Bouldin Index:** Measures the average similarity between clusters. Lower values indicate better clustering.
- **Within-Cluster Sum of Squares (WCSS):** Measures the sum of squared distances between data points and their cluster centroids. Lower values generally indicate compact clusters.

**2. Extrinsic Evaluation**

Extrinsic evaluation measures clustering quality by comparing generated clusters with known actual class labels.

Methods:

- **Adjusted Rand Index (ARI):** Measures similarity between predicted clusters and actual classes, adjusted for chance.
- **Normalized Mutual Information (NMI):** Measures the agreement between predicted clusters and actual classes.
- **Purity:** Measures the proportion of correctly grouped data points based on the dominant class in each cluster.

**Intrinsic vs Extrinsic Evaluation**

- Intrinsic evaluation does not require actual class labels.
  Extrinsic evaluation requires actual class labels.
- Intrinsic evaluation measures cluster compactness and separation.
  Extrinsic evaluation measures agreement with known classes.
- Intrinsic evaluation is useful for unlabeled datasets.
  Extrinsic evaluation is useful when ground-truth labels are available.

Conclusion: Intrinsic evaluation measures cluster structure, while extrinsic evaluation compares clusters with known class labels.

---

## Question 7: Explain the Elbow Method for Optimizing the Number of Clusters in K-Means. Also Explain Graph-Based and Spectral Clustering. (6 Marks)

**1. Elbow Method**

The Elbow Method is used to determine the optimal number of clusters (K) in K-Means clustering.

**Steps**

1. Run K-Means for different values of K.
2. Calculate the Within-Cluster Sum of Squares (WCSS) for each K.
3. Plot K values on the X-axis and WCSS on the Y-axis.
4. Observe the reduction in WCSS as K increases.
5. Select the K value where the reduction starts slowing down significantly.
6. This point is called the Elbow Point.

**WCSS Formula**

\[
WCSS=\sum_{i=1}^{K}\sum_{x\in C_i}(x-\mu_i)^2
\]

Where:
- K = Number of clusters.
- \(C_i\) = Data points in cluster i.
- \(\mu_i\) = Centroid of cluster i.

**2. Graph-Based Clustering**

- Represents data points as nodes in a graph.
- Similarity between data points is represented by edges.
- Groups strongly connected or similar nodes into clusters.
- Useful for identifying relationships in complex datasets.
- Example: Social network community detection.

**3. Spectral Clustering**

Spectral clustering is a graph-based clustering technique that uses eigenvalues and eigenvectors of a graph's similarity matrix or Laplacian matrix.

**Steps**

1. Construct a similarity matrix from the dataset.
2. Create the graph Laplacian matrix.
3. Calculate the required eigenvectors.
4. Represent data points in a lower-dimensional space using these eigenvectors.
5. Apply a clustering algorithm such as K-Means to group the transformed points.

**Applications**

- Image segmentation.
- Social network analysis.
- Document clustering.
- Complex nonlinear cluster detection.

Conclusion: The Elbow Method helps select the number of clusters, while graph-based and spectral clustering identify groups using relationships between data points.