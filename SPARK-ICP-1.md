# Getting started with Apache Spark

Download Aparche Spark from its official site, download sbt and Install IntellIJ

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/spark.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/IntelIJ.png)

Spark Transformation: Spark Transformation is a function that produces new RDD from the existing RDDs. It takes RDD as input and produces one or more RDD as output. Each time it creates new RDD when we apply any transformation. ... Two most basic type of transformations is a map(), filter()

Spark Action: Actions are RDD operations that produce non-RDD values. They materialize a value in a Spark program. In other words, an RDD operation that returns a value of any type but RDD[T] is an action.

Task1: Implementing a MapReduce program using Apache Spark.

Input file:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/IP1.png)

Here we are taking a text file as input and performing transformations and actions on the data input using MapReduce.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/scala1.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/IOP1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/IOP1.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/OP1.png)

Task2: Implementing a Secondary Sorting algorithm using Apache Spark

Here we are taking a text file as input, which contains the comma-separated time series values, where we are splitting the data by lines and applying flatMap and performing transformations and actions on the data input using MapReduce.

Input file:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/IP2.png)

Secondary Sort logic in scala:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/scala2.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/IOP2.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/OP2.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP1/DOCUMENTATION/OP2.1.png)
