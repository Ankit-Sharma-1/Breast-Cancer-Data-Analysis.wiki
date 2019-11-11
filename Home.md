Welcome to the Breast-Cancer-Data-Analysis wiki!

# Comparison of clusters using SSE

We observe the following across cluster
s 
For k = 2, there are 2 clusters of sizes 453, 230

Within cluster sum of squares by cluster: 4384.565 14938.609

(between_SS / total_SS =  60.1 %)

For k = 3, there are 3 clusters of sizes 260, 203, 220

Within cluster sum of squares by cluster: 1092.923  2986.404 14040.868

(between_SS / total_SS =  62.6 %)

For k = 4, there are 4 clusters of sizes 93, 111, 50, 429

Within cluster sum of squares by cluster: 3597.161 6294.649 2307.980 2753.301

(between_SS / total_SS =  69.1 %)

For k = 5, there are 5 clusters of sizes 261, 97, 188, 59, 78

Within cluster sum of squares by cluster: 1124.628 3812.577 1873.266 3188.576 3705.628

(between_SS / total_SS =  71.7 %)

Plotting the WSS across clusters we observe that the average distance to centroid falls rapidly until right k, then changes little

With k = 2, the clusters are too few with long distances to centroid

With k = 3, the clusters are just right with distances rather short

With k = 4,5 , the clusters are too many with little improvement in average distance

# Comparing different dendograms with different hclust values  
On comparison of dendograms created, we should have 3 subtypes of diseases. At height of 3, we can clearly see some entry points of malignant class clustered as a different category

Splitting the dataset into just 2 clusters is overgeneralisation of attributes. Keeping nclust = 3, we see that there is scope of having two subtypes to the malignant class

# Comparing different dendogram methods

We can observe that data is sensitive to the used agglomeration method

All three techniques are based on grouping clusters in bottom-up fashion (agglomerative clustering)

In single-linkage clustering similarity of two clusters is based on the two most similar (closest) points in the different clusters. Drawback of this method is its sensitive to noise. Also, there is a chaining phenomenon where clusters may be forced together due to single elements being close to each other, even though many of the elements in each cluster may be very distant to each other

For Complete linkage clustering, Similarity of two clusters is based on the two least similar (most distant) points in the different clusters. Limitation of this method is that it tends to break large clusters

In average linkage hierarchical clustering, the average pairwise distance between points in the two clusters is used. It is a compromise between the single-linkage and complete linkage clustering methods.

Based on the results,the default agglomeration method used is "complete"

# Decision Tree
The  most important variable is Bare.Nuclei because it is used in the first

The other important variables in no specific order are Uniformity.of.Cell.Shape, Bland.Chromatin, Normal Nucleoli and Mitosis

It is imporant to note that the variable chosen at low cuts are dependent of their combined performance with variables chosen in the above cuts

As such a variable with better feature ranking may be present in lower cuts

With a big certainty the variables not present at all have low imporantance

The classes can clearly be differentiated based on high importance varaibles such as Bare.Nuclei, Uniformity.of.Cell.Shape, Bland.Chromatin etc

We can clearly identify benign class (bottom left) based on imporant variable values : Bare.Nuclei <= 3, Uniformity.of.Cell.Shape <= 3, Normal.Nucleoli <= 3 and Mitoses <= 1

Similarly, malignant class has Bare.Nuclei > 3 and Bland.Chromatin > 2

By using different  testtype {MonteCarlo, Bonferroni, Teststatistics} we may achieve better results

# Knn

accuracy_knn1:  0.9634703

precision_knn1 recall_knn1   f1_knn1

2      0.9790210   0.9655172 0.9722222

4      0.9342105   0.9594595 0.9466667

accuracy_knn2: 0.9634703

precision_knn2 recall_knn2   f1_knn2

2      0.9858156   0.9586207 0.9720280

4      0.9230769   0.9729730 0.9473684

accuracy_knn3: 0.9726027

precision_knn3 recall_knn3   f1_knn3

2          1.000   0.9586207 0.9788732

4          0.925   1.0000000 0.9610390

accuracy_knn4: 0.9680365

precision_knn4 recall_knn4   f1_knn4

2      0.9859155   0.9655172 0.9756098

4      0.9350649   0.9729730 0.9536424

accuracy_knn5: 0.9680365

precision_knn5 recall_knn5   f1_knn5

2      0.9928571   0.9586207 0.9754386

4      0.9240506   0.9864865 0.9542484

We observe that f measure is best for knn = 3. Therefore it should be chosen. This further validates having 3 clusters


