# Spark GraphX and GraphFrames
GraphXis to RDDs as GraphFramesare to DataFrames
GraphFramesrepresent graphs: vertices (e.g., users) and edges (e.g., relationships between users).
GraphFramesare based uponSpark DataFrames
GraphXare based upon RDDs
Task1: Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created and concatenate chunks of data.

We are importing trip dataset and creating a Spark Dataframe named tripdf.
Registering dataframe into a temporary table, so that we can perform SQL queries on the dataframe.
We are concatenating the two columns "Start Station" and "End Station"


Task2: Remove Duplicates

We are performing this using the distinct(), to remove duplicates from the dataframe.


Task3: Name columns

Here we are naming the columns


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
