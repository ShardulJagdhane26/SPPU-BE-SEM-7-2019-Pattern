# Clustering – Exam Answers (Easy & Exam-worthy)

---

## a) With reference to Clustering, explain the issue of **Optimization of Clusters** [6]

### Meaning:
Optimization of clusters means **improving clustering quality** so that clusters are compact and well separated.

### Issues in Optimization:
1. **Choosing number of clusters (K):**
   - Wrong K leads to poor clustering
   - Solved using Elbow method, Silhouette score, domain knowledge

2. **Initialization sensitivity:**
   - Algorithms like K-means depend on initial centers
   - Different starts → different results

3. **Local optimum problem:**
   - Algorithm may stop at a sub-optimal solution

4. **Scalability:**
   - Large datasets increase computation time

5. **Cluster shape & density:**
   - Some algorithms fail for non-spherical or varying density clusters

### Solutions:
- Run algorithm multiple times
- Use better initialization
- Use suitable clustering method

---

## a) How would you choose the number of clusters when designing a **K-Medoids** clustering algorithm? [6]

### Methods to choose K:

1. **Elbow Method:**
   - Plot K vs total cost
   - Choose point where cost reduction slows

2. **Silhouette Coefficient:**
   - Measures how well points fit within clusters
   - Higher average silhouette → better K

3. **Domain Knowledge:**
   - Use real-world understanding of data

4. **Cross-validation (if labels exist):**
   - Compare clustering quality externally

5. **Trial and comparison:**
   - Run K-medoids for different K values and compare results

### Conclusion:
Optimal K balances **compactness** and **separation** of clusters.

---

## b) Why is **Density-Based Clustering** used? Explain any one method. [6]

### Why Density-Based Clustering is used:
- Finds **clusters of arbitrary shape**
- Automatically detects **outliers**
- No need to predefine number of clusters

---

### Example: **DBSCAN**

### Working:
- Uses two parameters:
  - ε (epsilon): neighborhood radius
  - MinPts: minimum points required

### Types of points:
- **Core point:** has enough neighbors
- **Border point:** near a core point
- **Noise:** outlier

### Advantage:
- Handles noise well
- Finds non-convex clusters

### Disadvantage:
- Parameter selection is difficult

---

## a) Compare **Intrinsic evaluation** with **Extrinsic evaluation** [6]

| Aspect | Intrinsic Evaluation | Extrinsic Evaluation |
|------|---------------------|---------------------|
| Uses labels | No | Yes |
| Ground truth needed | Not required | Required |
| Measures | Compactness & separation | Match with true labels |
| Examples | Silhouette, DBI | Purity, Precision |
| Applicability | Real-world clustering | Benchmark datasets |
| Limitation | May not match intuition | Labels may not exist |

---

## b) Explain **Graph-Based Clustering** [6]

### Definition:
Graph-based clustering represents data as a **graph** and finds clusters as **strongly connected groups**.

### Explanation:
- Data points → nodes
- Similarity → edges
- Clusters → dense subgraphs

### Working:
- Build similarity graph
- Analyze connectivity
- Partition graph into clusters

### Features:
- Handles complex cluster shapes
- Based on graph theory

### Examples:
- Spectral clustering
- Community detection

---

## c) Explain **Spectral Clustering algorithm** [5]

### Idea:
Spectral clustering finds clusters by **cutting a similarity graph** using eigenvectors.

### Steps:
1. Construct similarity matrix
2. Build Laplacian matrix
3. Compute first K eigenvectors
4. Apply K-means on eigenvectors

### Advantages:
- Finds non-convex clusters
- Works well for image segmentation

### Disadvantages:
- Computationally expensive
- Parameter tuning required

### Conclusion:
Spectral clustering is a powerful **graph-based clustering** method for complex data.

---
