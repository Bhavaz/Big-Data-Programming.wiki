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
Import the dataset
Import the dataset as a csv file and create data frames directly on import, then create graph out of the data frame created

Input :

Concatenate chunks into list & convert to DataFrame
I performed concatenation of two columns named 'lat','lan' from the Stations dataframe.

Input :


Output :

Remove duplicates
The 'distinct' command is used to check for any duplicate values in the dataframes.

Input :


Output :

Name Columns, Output DataFrame, Create vertices
  
Show some vertices
Input :


Output :

Show some edges
Input :


Output :

Vertex in-Degree
Input :


Output :

Vertex out-Degree
Input :

Output :

Apply the motif findings
The motif findings is nothing but finding the sub-graphs which can be traversed in either ways. Here, the pattern which is considered is 'a to b' and 'b to a'.

Input :


Output :

Bonus
Vertex degree
Input :

Output :

What are the most common destinations in the dataset from location to location
This is being done using the groupby function and set the limit to 10 inorder to display the top 10 common destinations.

Input :

Output :

What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.
This is being implemented using the join operation.

Input :

Output :

Save graphs generated to a file
The graphs that are generated for both the vertices and the edges are to be stored in a seperate vertices and edges folder.

Input :


Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4%20op.png)
Task5: Create vertices.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3.png)
Here we are creating vertices and edges. Vertices takes the default column 'id'. We are aliasing name as id and creating vertices. For edges we are taking Start Station as source and End Station as destination.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4%20op.png)

Task6: Show Vertices.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4%20op.png)
Task7: Show Edges.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3.png)
Here we are showing edges, which contains source and destination.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4%20op.png)

Task8: Vertex inDegree
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4%20op.png)
Task9: Vertex outDegree
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4%20op.png)
Task10: Apply the motif findings
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3.png)
Build more complex relationships involving edges and vertices using motifs. The following cell finds the pairs of vertices with edges in both directions between them. The result is a DataFrame, in which the column names are motif keys.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.4%20op.png)