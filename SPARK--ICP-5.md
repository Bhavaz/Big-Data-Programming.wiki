# Spark GraphX and GraphFrames
GraphXis to RDDs as GraphFramesare to DataFrames
GraphFramesrepresent graphs: vertices (e.g., users) and edges (e.g., relationships between users).
GraphFramesare based uponSpark DataFrames
GraphXare based upon RDDs
Task1: Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created and concatenate chunks of data.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.1.png)
We are importing trip dataset and creating a Spark Dataframe named tripdf.
Registering dataframe into a temporary table, so that we can perform SQL queries on the dataframe.
We are concatenating the two columns "Start Station" and "End Station"


Task2: Remove Duplicates
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.2.png)
We are performing this using the distinct(), to remove duplicates from the dataframe.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.2%20op.png)

Task3: Name columns
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3.png)
Here we are naming the columns
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP5/DOCUMENTATION/TASK1/1.3%20op.png)

Task4: Output dataframe:

Here the dataframe to a parquet file


Task5: Create vertices.

Here we are creating vertices and edges. Vertices takes the default column 'id'. We are aliasing name as id and creating vertices. For edges we are taking Start Station as source and End Station as destination.


Task6: Show Vertices.



Task7: Show Edges.

Here we are showing edges, which contains source and destination.


Task8: Vertex inDegree



Task9: Vertex outDegree



Task10: Apply the motif findings

Build more complex relationships involving edges and vertices using motifs. The following cell finds the pairs of vertices with edges in both directions between them. The result is a DataFrame, in which the column names are motif keys.
