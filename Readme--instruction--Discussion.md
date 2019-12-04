# Welcome to the ObjectTrackingSystem-Demo wiki!

## How to build (instructions)
## How to run instructions
### Prose answers in plain text, Markdown formatted files.

## How to build (instructions)


### **### Solution approach:**
* Part-1: code that solves the problem
* Part-2: prose discussion of the problem and your solution

The solution process implements the K-Mean algorithm for clustering of observed polar coordinates. The K-mean algorithm belongs to class of Unsupervised Learning and offers the following advantages:

* Easy to implement
* Relatively fast and efficient

The K-Mean algorithm only has one parameter to tune and potentially can easily discover the direct impact of adjusting the value of parameter K (e.g. K=1, 2, 3, ..., the size of data set), discussed in the section **Optimal Number of Cluster K**.

### Assumptions made in the solution are:

* A- Per-provided input data, I assumed three (3) clusters, **K= 3**, and called clusters: 0,1, and 2, respectively. Refer to the **Sensitivity Test** section for recommended optimal solution to find an optimal K.
* B- An initial centroid  values/theta of feature, are taken from the input data.
* C- For computational iterations, I assumed two centroids, values are from input theta values, example: {0.0,  0.0,  0.0} and {70.9, 152.3, 280.9} corresponding to data in input input0.txt file.
* D- In the interest of time/simplicity, the input data are embedded in the Java application, rather than the application open/read data from text or csv file
* E- The solution application is coded on Java language, Java 8 \ JRE 1.8.x libraries 

### The Build Logic instructions 
Building process for the solution is an **iterative approach** and starts with above initial assumptions and data observation

In each iteration, the solution builds a new centroid (an array of each cluster center), and the corresponding three clusters. 
The steps of the each iteration are:

1- For each  centeroid theta value, computed absolute distance of values of theta in the current centroid
and corresponding values of theta in the input cluster.  We create/compute three current clusters of the **distance**, for this case we built 3 current clusters.

2- For the three cluster in step 1, build a new an array of **indexes-cluster number** (numbers are 0, or 1 or 2) corresponding with the minimum theta values from the three current distance-clusters.

3- Build three new clusters from the input data-set, corresponding to the indexes-cluster number,  respective to index 0, index 1, and index.

4- For each new cluster, we compute the **mean-value** of theta values of its elements. 

5- A **new centroid** is formed with the **computed mean-values**- in this problem, the new centeriod has three values.

6-  The **next iteration** starts with the **same input data and the new centrold**(array)

***

7- The iterative process of the above (steps 1-6) continues until two successive new centroid values of thetas **converge** to the same values or to an acceptable tolerance/accuracy. Then, the computational iteration has _reached acceptable / optimal values and the iterations stops._

8- The resulting **new centroid and corresponding clusters are final solution**.

### Development Tools

The Java application is built on Eclipse IDE as Java Project with Java Run time 1.8 and no external dependency.

### Algorithm-Model Training:

The algorithm have been tested/trained with three data sets, each set embedded in the application with respective initial centroid. The output value for final centroid are very close to provided answer. for input0.txt

## How to run instructions
Three input data sets and respective initial chosen centroids are coded  as input and only one data set at the time is used. The other two dataset and their initial centroid values are commented out. The output for respected centroid values/theta are commended out at the end of the application code.

User can check out the the project from Github and run the project on Eclipse IDE or on command line.


### Test Process
Test process includes using a selected centroid values from corresponding to  input.txt file respectively.
For example, **Computed centroid** : 78.04  177.44  344.55  vs **provided output**  76.2,179.4,342.6 (output0.txt)

### Solution Validation and Accuracy:
Test process includes using a selected centroid values from corresponding input.txt file, respectively, embedded in the Java application and run the Java  application project using Eclipse IDE
-For each input files (input0.txt, input1.txt, and input2.txt),  a respective initial centroid theta values  is taken from the input file observing the data in each relevant quadrant of theta domain.  These data have been used for testing the application. 
summary of Test results for centroids and corresponding values provided outout are given bellow:

 Output for input0.txt (output0 : 76.2, 179.4, 342.6)  vs New Centroid is : (78.04, 177.44, 344.55)

 Output for input1.txt (output1 : 48.3, 220.1, 290.3)  vs New Centroid is : (51.67, 210.9 , 291.84)

 Output for input2.txt (output2 : 48.3, 220.1, 290.3)  vs New Centroid is : (44.28, 184.74, 302.23)

### Prediction for new centroid

 for input data set file : input3.txt  : **New Centroid is (11.47 132.68 354.33)**

The output results are final new centroid theta values, which are very close to the provided output values in the provided output  files(output0.txt, output1.txt, and output2.txt). The calculated final centroid theta values are much closer to provided output, much lower than 20 degrees acceptance criteria.

### Sensitivity Test:

**Optimal Number of Cluster K-** 

For this solution, assumed the number of clusters of **K=3** based on **visualization** of graphical points shown on the problem statement. The visual observation refers to _Red points are features, green circles are clusters_. Further analysis is recommended to find an optimal number of clusters, K, based on plotting an "Elbow" curve (K-Mean score vs K) and based on lower e decide on an optimal value of K for the given data sets. Alternatively, use a better metric such as the _Silhouette Coefficient_ to estimate the optimal number of clusters. 

**Discussion of Data Consistency**

A possible of drawback of the K-Mean algorithm is the decision of K value can affect the results. This effect explains the _difference_ between _calculated solution for centroid_ and _provided values_ for the _three sets of centroids_, naming for input files input0.txt, input1.txt, input2.txt, respectively. However the differences in thetas are reasonably accurate.

Another possible drawback is the assumed location/thetas of the initial centroids  random fashion. The  random values selected from the data set values(thetas) result values that may not be comparable to provided values and this difference shows lack of consistency.

 For dataset file input4.txt, sensitivity data analysis, based on input data observation, I
 run two data sets to fix outlier single input 23.7 and  New Centroid is (23.7 157.61, 287.17).
# 