**Python ICP6**

**K-Means Clustering:**

In this module we dealt with clustering concept and K-Means clustering introduction and working procedure by applying feature scaling, feature extraction, Principal Component Analysis.Evaluated model performance on Silhouette score and used Elbow method to determine number of clusters.

**Problem: 1.Apply K means clustering in this data set provided**

**below:https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy**

**Remove any null values by the mean.**

Imported basic libraries required and read dataset using pandas read_csv then read all columns to X and filled null values with mean applied all over columns using lambda function.Screenshot is attached below.

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ICP6/Screenshots/fillnull.JPG)

**Use the elbow method to find a good number of clusters with the K-Means algorithm**

Used Elbow method to determine number of clusters as we can see in diagram below that curve started linear from point 3 so we considered number of clusters as 3. Screenshot is attached below showing plot.

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ICP6/Screenshots/elbow.JPG)

**2.Calculate the silhouette score for the above clustering**

In this applied K-means algorithm on the data read and calculated Silhouette score where it shows 0.46. Silhouette score is defined from range [-1,1]. Screenshot is attached below showing score.

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ICP6/Screenshots/SS.JPG)


**3.Try feature scaling to see if it will improve the Silhouette score**

Applied feature scaling so that all values are in same range without variables dominated by other. Then applied again K-means algorithm on the scaled data and checked Silhouette score we can observe that there is decrease in the score after applying scaling and screenshot is attached below.

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ICP6/Screenshots/SSafter.JPG)


**4.Apply PCA on the same dataset. a.You can try different variation like PCA+KMEANS , SCALING+PCA+KMEANS.**

Applied PCA on the dataset by taking components as 2 so in the result all dataset gets converted into two columns and applied K-means on this PCA data. Checked Silhouette score for the data applied with PCA and K-means it shows 0.57. Below is screenshot attached with results.

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ICP6/Screenshots/pca.JPG)


Checked Silhouette score for the data applied with PCA and K-means and Scaling it shows 0.45. Below is screenshot attached with results.

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ICP6/Screenshots/pcaafter.JPG)


**It clearly shows that applying PCA with K-means increases the score from scores calculated earlier**


**All scores are togetherly displayed here.**

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ICP6/Screenshots/allscores.JPG)


**Visualize Results Three Clusters are visualized in three different colours below.**

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ICP6/Screenshots/plot.JPG)
