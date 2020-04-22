# Module 2 : ICP 5 : GraphX & Graph Frame
GraphFrames Overview
GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames. This extended functionality includes motif finding, DataFrame-based serialization, and highly expressive graph queries.

What are GraphFrames?
GraphX is to RDDs as GraphFrames are to DataFrames.

GraphFrames represent graphs: vertices (e.g., users) and edges (e.g., relationships between users). If you are familiar with GraphX, then GraphFrames will be easy to learn. The key difference is that GraphFrames are based upon Spark DataFrames, rather than RDDs.

GraphFrames also provide powerful tools for running queries and standard graph algorithms. With GraphFrames, you can easily search for patterns within graphs, find important vertices, and more. Refer to the User Guide for a full list of queries and algorithms.

# Installation requirements
Required dependency Graphx, GraphFrame

# Limitations:
Issues encountered with version of the Scala being that graph frame has got compatibility issues
Graphframe requires resolver group to resolve the required dependency.

# Procedure :
1. Import the dataset

Import the dataset as a csv file and create data frames directly on import, then create graph out of the data frame created

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.1.png)

2. Concatenate chunks into list & convert to DataFrame

I performed concatenation of two columns named 'lat','lan' from the Stations dataframe.

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.2.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.2%20op.png)

3. Remove duplicates

The 'distinct' command is used to check for any duplicate values in the dataframes.

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3%20op.png)
4. Name Columns, Output DataFrame, Create vertices
Input :
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4.png)

Output :
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4%20op.png)  

5. Show some vertices

Input :
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.5.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.5%20op.png)

6. Show some edges

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.6.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.6%20op.png)
7. Vertex in-Degree

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.7.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.7%20op.png)

8.Vertex out-Degree

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.8.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.8%20op.png)

9. Apply the motif findings

The motif findings is nothing but finding the sub-graphs which can be traversed in either ways. Here, the pattern which is considered is 'a to b' and 'b to a'.

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.9.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.9%20op.png)

# Bonus
1. Vertex degree

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/BONUS/b%201.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/BONUS/b%201%20op.png)
2. What are the most common destinations in the dataset from location to location
This is being done using the groupby function and set the limit to 10 inorder to display the top 10 common destinations.

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/BONUS/b%202.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/BONUS/b%202%20op.png)

3. What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.
This is being implemented using the join operation.

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/BONUS/1.3.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/BONUS/1.3%20op.png)

4. Save graphs generated to a file

The graphs that are generated for both the vertices and the edges are to be stored in a seperate vertices and edges folder.

Input :
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/BONUS/1.4.png)

Output :
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/BONUS/1.4%20op.png)