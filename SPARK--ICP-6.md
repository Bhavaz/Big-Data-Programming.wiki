# Title: Spark GraphX and Graph Frames part II
As we have discussed about GraphX features and implementation. Now let us learn about few more algorithms and features related to Graphx.

### Task1:Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.

As we have used trip dataset in the last class, we are using the same dataset here. We are creating a Spark Dataframe and importing few of the required libraries.

Input:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/ip1.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op1.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op1.2.png)

### Task2: Triangle Count.

Computes the number of triangles passing through each vertex.
Input:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/ip2.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op2.png)

### Task3: Shortest Path

Computes shortest paths to the given set of landmark vertices, where landmarks specify by vertex ID.

Input:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/ip3.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op3.png)

### Task4: Page Rank Algorithm

Identify important vertices in a graph based on connections.

Input:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/ip4.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op4.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op4.2.png)

### Task5: Writing to a file.

Writing results to a parquet file.

Input:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/ip5.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op5.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op5.2.png)

## Bonus:

### Task1: Apply Label Propagation Algorithm.

Run static Label Propagation Algorithm for detecting communities in networks.

Each node in the network is initially assigned to its own community. At every superstep, nodes send their community affiliation to all neighbors and update their state to the mode community affiliation of incoming messages.

LPA is a standard community detection algorithm for graphs. It is inexpensive computationally, although (1) convergence is not guaranteed and (2) one can end up with trivial solutions (all nodes identify into a single community).

Input:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/ip6.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op6.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op6.2.png)

### Task2: Apply BFS Algorithm.

Input:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/ip7.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP6/DOCUMENTATION/op7.png)


References :

https://spark.apache.org/docs/latest/graphx-programming-guide.html
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html