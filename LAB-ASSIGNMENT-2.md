# Team 2

Name : Bhavaz Akula     (Task-2,3)                                          Class ID : 3

Name : Ahamed Raziuddin (Task-1)                                            Class ID : 15

Name : Dinesh Kusam     (Task-4)                                            Class ID : 9

Name : Alex Acesnveil   (Task-3 logic)                                      Class ID : 2  

Apache Spark is an open-source distributed general-purpose cluster-computing framework. Spark provides an interface for programming entire clusters with implicit data parallelism and fault tolerance. Originally developed at the University of California, Berkeley's AMPLab, the Spark codebase was later donated to the Apache Software Foundation, which has maintained it since.

# Part 1: Finding Facebook's common(mutual) friends.

Importing the required packages.
Creating a function to map friends to the users
Removing the friends from the list, who is non-mutual in the list.
Sorting the list and storing it to a variable
Feeding the input of text file with contents user and his friends.
Splitting the line into the profile and his friends.

# Aim: Implement the MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark. 
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task-1/process.PNG)
## Installations:
PyCharm IDE would be required and need to be installed from Jetbrains  Community.
Pyspark installation would be required.
## Introduction:
PySpark is the Python API written in python to support Apache Spark. Apache Spark is a distributed framework that can handle Big Data analysis.
# Approach:
### Step-1) 
Takes the input as 
A -> B C D
B -> A C D E
C -> A B D E
D -> A B C E
E -> B C D
 
### Step -2) Splitting phase : 
split all friends as (a c)(a d)(a e) (a b) so on as shown in below image:


![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/splitting.PNG)

### Step-3) Map Phase: 
Grouping the friends based on the mutual pair key with all their corresponding friend as
 i) (a c), b
ii) (a d), b
iii) (a b), c and so on as shown below image:


![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/mapping.PNG)

### Step-4)Reduce phase : 
Reducing the grouped friends into mutual friends as shown below.


![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/reducing.PNG)
### sample Output:
Finally, we get the mutual friends list from reducer class as shown below:


![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/outputimage.PNG)
#  Input : Real data: facebook_combined.txt:
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task-1/realdataset.PNG)
# Program:
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task-1/code-1.PNG)
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task-1/code-2.PNG)
# Output:
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task-1/code-2.PNG)
 
# Part 2

Aim : Create a Spark DataFrame using one of the datasets and try to use all different StructType.

DATASET : [https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv]

(https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv)

* This WorldCupMatches share data used in this example is free for use by the public on the website linked above.
* StructType objects define the schema of Spark DataFrames. 
* StructType objects contain a list of StructField objects that define the name, type, and nullable flag for each column in a DataFrame. 
* StructType columns are a great way to eliminate order dependencies from Spark code.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/2%20.dataframes.png)

built.sbt

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/1%20.sbt%20build.png)

Perform 10 intuitive questions in Dataset, and Perform any 5 queries in Spark RDD’s and Spark Data Frames.
Input :
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/3.%20ten%20queries1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/4.ten%20queries2.png)

RDD -

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/5.%205%20rdd%20and%20df.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/6.%205%20rdd%20and%20df1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/7.%205%20rdd%20and%20df1.png)
  
Output :
 
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op01.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op02.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op03.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op04.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op05.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op06.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op07.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op08.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op09.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op10.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op11.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task2/op12.png)
         
# Part 3

Aim : Spark Streaming : Perform Word-Count on Twitter Streaming Data using Spark.

* Twitter offers two APIs.
* One search API that essentially allows us to retrieve tweets based on search terms. 
* Twitter offers a live streaming API which allows to ingest tweets as they are emitted in the blogosphere.

1. Here we are creating a Twitter developer account to get authorize the twitter data.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/Twiiter%20Account.png)

2. On successful account creating we will receive Access token, access secret, consumer key and consumer secret key to authorize the Twitter data.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/twitter%20API%20key.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/Twitter%20Secret%20keys.png)

3. In the spark part we are creating a Streaming Context to stream the twitter data.
4. Writing the logic for word count.
5. Mentioning the awaitTermination function, so that the user can terminate the streaming word count process whenever required

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/1.%20Twitter1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/2.%20Twitter2.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/3.%20TwitterStreaming.png)

Output :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/4.%20TwitterStreaming%20op.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/5.%20Twitter-wc-op1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task3/6.%20Twitter-wc-op2.png)

Task4: Spark Graphx Graph processing is an important aspect of analysis that applies to a lot of use cases. Fundamentally graph theory and processing are about defining relationships between different nodes and edges. Nodes or vertices are the units while edges define the relationships between nodes. This works great for social network analysis and running algorithms like PageRank to better understand and weigh relationships.

Some business use cases include looking at central people in social networks (identifying who is most popular in a group of friends), ranking the importance of papers in bibliographic networks (which papers are most referenced), and of course ranking web pages.

DATASET LINK : https://www.kaggle.com/stkbailey/nashville-meetup

This Nashville-meetup share data used in this example is free for use by the public on the website linked above. The way you’re going to orient your analysis is by making every vertex a station and each trip an edge connecting two stations. This creates a directed graph.

Here we are creating a spark dataframes by importing 'group-edges.csv' and 'meta-groups.csv' dataset.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task4/Pagerank1.png)

Creating edges and vertices from the dataframe.Creating a graphs of edges and vertices. 

Page Rank Algorithm: PageRank is a link analysis algorithm and it assigns a numerical weighting to each element of a hyperlinked set of documents, such as the World Wide Web, with the purpose of "measuring" its relative importance within the set. The algorithm may be applied to any collection of entities with reciprocal quotations and references. The numerical weight that it assigns to any given element E is referred to as the PageRank of E and denoted by {\displaystyle PR(E).} PR(E).
A PageRank results from a mathematical algorithm based on the webgraph, created by all World Wide Web pages as nodes and hyperlinks as edges.

Here we are performing page rank on 'id', which retrieves the ids and their ranks(probability among all the ids).
For each iteration the Probability is updated.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task4/Pagerank2.png)

Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task4/op1.png)
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task4/op2.png)
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task4/op3.png)
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB2/DOCUMENTATION/Task4/op4.png)

B) As we could see in the output "Franklin - Developer" has highest probability of 1.015, which means that organization is repeated more number of times in the csv file. 

References :

https://stackoverflow.com/questions/52563151/pyspark-finding-friend-recommendations-for-users-based-on-mutual-friends
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html#basic-graph-and-dataframe-queries
https://www.toptal.com/apache/apache-spark-streaming-twitter