# A. Description about the ICP

This lesson covers KMeans clustering and dimension reduction using PCA

# B. Objective 

### Part 1

Apply K means clustering in the data set provided below:

Data set: https://umkc.app.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy

Description: https://umkc.app.box.com/s/okcxw829g3m5efkljbtwpoft23bmvvnw

* Remove any null values by the mean
* Use the elbow method to find a good number of clusters with the KMeans algorithm
* Calculate the silhouette score for the above clustering

### Part 2

Try feature scaling and then apply KMeans on the scaled features. Did that improve the Silhouette score? If Yes, can you justify why

### Part 3

Apply PCA on the same dataset. Apply kMeans algorithm on the PCA result and report your observation if the silhouette score improved or not?

# C. Design/ implementation

Output of original source code:

**Clustering.py**

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/1.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/2.png)

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/3.png)

It has a silhouette score of 0.55

**PCA.py**

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/4.png)

### Part 1

The first step is to change all null values to the columns mean. This is the code I used. The print statements show that the 314 null values have been replaced.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt1_code1.png)

Next, I implemented the script for the elbow method. I decided to change the range from 10 to 30.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt1_code2.png)

Here is the elbow model output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt1_output1.png)

I based off the elbow method, I set nclusters (k) to 6.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt1_code3.png)

Lastly, get the silhouette_score, I used the following code.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt1_code4.png)

Output:

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt1_output2.png)

This shows a silhouette score of 0.37, which I think is about what is expected.

### Part 2

Here I used most of the same script, except I scaled the features.

The elbow model looks very similar.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt2_output1.png)

However, the silhouette score is lower. It is still greater than zero, which is good.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt2_output2.png)

### Part 3

Next I used PCA and transformed the data. The rest of script to run the k means algorithm is the same.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt3_code1.png)

The elbow method graph looks more distinct here.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt3_output1.png)

This produced a silhouette score better than Part 2 but about the same as Part 1.

![](https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/Screenshots/pt3_output2.png)

# D. Video link 

https://github.com/elizabeth-nastoff/Python-and-Deep-Learning---Spring-2021/blob/master/Lesson%206/video_6.mkv

# E. Conclusion 
### I. What you have learned from the ICP 

PCA was a new concept to me. It seems to be a very useful tool for good results.

### II. What challenge you have faced

I thought it was difficult to decide the optimal value for k. The elbow graphs don't give an exact result, they have to be interpreted. But after changing the K value around, I think I choice the right ones, it just took some time.