# Title: Big Data Programming Lab Assignment#1

### Team Members and Collaboration:
Group Id: 2
* **AHAMED RAZIUDDIN(15)** --MapReduce algorithm to find facebook mutual friends list(TASK-1).
* **DINESH KUSAM** -- MapReduce algorithm to perform analysis on Youtube dataset (Task 2).
* **BHAVAZ AKULA** -- HIVE and SOLR use-cases (Task 3)
* **ALEX ACSENVIL** --

This is the lab exercise for Big Data Programming course. There are 3 tasks in this lab to be executed.

### Task 1: Implementing a MapReduce algorithm to find mutual friends on Facebook.
For this task, we are taking an adjacency matrix as input. At the initial stage, we are taking a list of person's and their friends list. The friend's list is sent to the record reader and map stage sorts out the friends of two persons at an instance using the principle of one to many in the alphabetical order. In the map output, the two friends are taken as a key and their mutual friends are retrieved as a value pair. Once the map phase is successfully completed, then in the sorting phase the friends are sorted in the alphabetical order. The output is displayed as an adjacency matrix or the list of friends and their mutual friends in the alphabetical order.
### Introduction:

This lab assignment is for understanding Hadoop map-reduce and implementing map-reduce algorithms to find mutual friends on Facebook.

### Task Objective
Implementing the MapReduce algorithm for finding mutual friends in Facebook. Running the MapReduce algorithms on apache Hadoop.

## Approach:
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



### Output:
Finally, we get the mutual friends list from reducer class as shown below:


![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/outputimage.PNG)

## Workflow and code snippets:
### Mapper:
i)	Create a mapper  class,
ii)	Read the input from main  and split the lines of input with delimiter “=>” and save into string array kvArray[].
iii)	If length >0 ,kyArray[0] is taken as key and kyarray[1] as value, we split at tabspace and store as key  in kyarray[1]
iv)	for all kvarray[1] as nextkey  if nextkey >0 we add it to previous key and save as outputkey into outtext and values as outval as (A B)..
               and finally Both outtext as keys and outval as values 
                              we write it to context and read by reducer class.
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/mapclass.PNG)
### Reducer:
i)	Create a reducer class and group data based on the key values
(A,B) or (B,C) and their list of friends,and then finally reduce to
find the mutual friends of (A,B).
![](https://github.com/Bhavaz/Big-Data-Programming/blob/
master/LAB1/DOCUMENTATION/TASK1/reduceclass.PNG)
### main class:
The Main takes input from the mentioned input file and produces the output, which also acts as a driver to set mapper and reducer classes. Mapper gets input from main and reducer sends output to main and then main sends to a given output file.


![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/mainmethod.PNG)


Diagrammatic representation of the MapReduce algorithm implemented and its stages.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/FLOWMAPRED.png)

### execution:
creating dir in hdfs
moving input file to  dir in hdfs.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/inputtocloudera.PNG)
We are using a jar file and feeding it to Hadoop:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/runningprogram.PNG)
![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/runningprogram-1.PNG)


##  Output visualization in hue:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK1/output.PNG)

### Conclusion:
Hadoop map-reduce groups, maps and reduces into  the mutual friends list, very efficiently when the list of friends is given, MapReduce algorithm is very  efficient, accurate and fast


### --Contributions for Task1: AHAMED RAZIUDDIN---


### Task2: MapReduce algorithm to perform analysis on Youtube dataset.

**Task Objective:**

Implement MapReduce algorithm to perform Youtube data set analysis. Using the Youtube dataset, conduct some research and draw conclusions such as what are the top 10 rated videos on YouTube, which have posted the most videos.

### Problem set 1

Find out what are the top 5 categories with the maximum number of videos uploaded.

### Problem set 2

Find the top 10 rated videos on youtube.

The directories and data has been saved in hadoop as follows:

[cloudera@quickstart ~]$ hadoop fs -mkdir Lab1

[cloudera@quickstart ~]$ hadoop fs -mkdir Lab1/input

[cloudera@quickstart ~]$ hadoop fs -put /home/cloudera/youtubedata.txt Lab1/input/

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/Directories_and_inputs.png)

### Approach:

**Problem set 1:**

You can find the source code for that set of issues here. The goal for this dataset is to map the categories in the mapping stage to each video, then reduce them to a number of videos in each category in the reduced stage and maintain a list of the top 5 categories with the most videos.

The mapping stage is relatively straight forward with mapping the category of each video as a key to the value of a video count of 1. The problem is that the dataset has been demarcated and some of the data is incomplete and has no values beyond a video description. They were filtered out for these videos by writing only those with the correct details with the code below:

The next challenge was to lower the categories into a video count and place them in the top 5 list of categories if they already had more than the categories in the list. To maintain the list, the reducer class required a dynamic array to store the list of category and count pairs:

The reducer's first operation was counting the videos with the same label. Upon completion of the count, the category and count were either added to the list in order to addToArrayList method if the list was less than 5 categories, or if the last item in the list had a lower count in which case the last item was removed and the current category was placed in the correct place:

The addToArrayList method has been used to manage the addition of data to a list and to retain the priority: after all categories have been reduced, the cleanup method is called to write the resulting list to the output:

**Code Snippets:**

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/problem1_code1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/problem1_code2.png)

The jar file was complied with in eclipse after all the coding was done and used in the cloudera terminal with:

[cloudera@quickstart ~]$ hadoop jar /home/cloudera/question2.jar problem1 Lab1/input/youtubedata.txt output

**Execution:**

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/execution_1.png)

### Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/output_1.png)

**Problem set 2**

The obstacles to this set of problems were somewhat similar to those of the first set of problems. A list of the top 10 videos with the highest rating was created by the mapper required to associate the rating with the video ID and the reducer.

In the mapping stage, all that needed to be done was to divide each row into video data and split each data entry by tab, then move to the reducer through the key / value pair. The video ID was passed to the reducer as the key, and rating as the interest. Any row that was not passed to the reducer without a rating:

A dynamic array was used in the reducer class to keep the key / value pairing of the video ID and ranking of the top 10 videos in order to. Items were added in the same way as with the system as defined in problem set 1. The reduction challenge is simply to get the rating from the score for each video and then add it to the top 10 list if the list includes fewer than 10 videos or add the video to the list if it has a higher rating than the lowest rating while also eliminating the lowest rating and adding the video in the correct position.

Until all of the videos have been reduced to a top 10 list, the cleanup method is run and the top 10 list created is written to the output.

**Code Snippets:**

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/problem2_code1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/problem2_code2.png)

The jar file was complied with in eclipse after all the coding was done and used in the cloudera terminal with:

[cloudera@quickstart ~]$ hadoop jar /home/cloudera/question2.jar problem2 Lab1/input/youtubedata.txt Lab1/output2

**Execution:**

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/execution_2.png)

### Output:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK2/Output_2.png)


**Contribution for Task2: DINESH KUSAM**

Task3: HIVE Usecase.

For this task, we have chosen the Super Heroes Dataset which was provided. There are two CSV files in the dataset directory. We have created two tables by name heroinfo and heropowers table and joining them.

Creating  Database:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/TABLES/Hive%20Database%20Lab1.png)

Creating table heropowers and heroinfo and Loading the data into the table:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/TABLES/heroinfo%20creation%20and%20uploading.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/TABLES/heropowers%20table.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/TABLES/load%20data%20into%20heropowers.png)

Query1: select gender,race,eye_color, count(*) from heroinfo group by gender, race, eye_color order by race;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/Hive-QUERY1.png)

Query2: select publisher,name, concat(race,eye_color,hair_color) from heroinfo;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/Hive-QUERY2.png)

Query3: select race,gender,max(height) from heroinfo where height>0 and gender <> '' group by race, gender;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY3.0.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY3.1.png)

Query4: select publisher,upper(race),substr(alignment,0,1) alignment,count(*) from heroinfo group by publisher, race, alignment;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY4.0.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY4.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY4.2.png)

Query5: select publisher, race,concat(max(weight),'H') from heroinfo where publisher<>'' group by publisher, race
union all
select publisher, race,concat(min(weight),'L') from heroinfo where publisher<> '' group by publisher, race;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY5.0.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY5.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY5.2.png)

Query6: select upper(race) race,substr(lower(gender),0,1) gender,avg(weight) from heroinfo group by race, gender;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY6.0.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY6.1.png)

Query7: select(h.name) name, h.gender,h.race,h.publisher from heroinfo h join heropowers s on h.name=s.hero_names where agility = false and durability = false;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY7.png)

Query8: select name, publisher,hair_color from heroinfo where lower(publisher) like 'nbc%';

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY8.png)

Query9: select publisher, alignment,count(*) from heroinfo where publisher<> '' group by publisher,alignment;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY9.png)

Query10: select hero_names from heropowers where Speed_Force = true and Time_Travel= true and Super_Speed = true;

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/HIVE/QUERIES/HIVE-QUERY10.png)

Task3: Solr

For this task, we have chosen heroes_information.csv from the same superhero dataset. Here we have created a collection by name superheroes2 and edited the schema and added the dynamic fields which are required.

Creating a Solr collection:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/SETTING%20UP%20SOLR/1.create%20tmp.png)

Editing the schema and adding the dynamic fields:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/SETTING%20UP%20SOLR/2.schemaXML.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/SETTING%20UP%20SOLR/3.instancedir.png)

Uploading the document on Apache Solr cluster:

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/SETTING%20UP%20SOLR/4.uploading%20csv.png)

Query1: Basic Search

In the query we are searching for a keyword "Batman", the output displayed will the row containing the keyword or superhero name Batman.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY1.png)

Query2: NestedQuery: Boolean +

In this query, we are using the boolean operator +, which requires both the terms in the search query to be present in the file.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY2.png)

Query3: NestedQuery: Boolean AND

Requires both terms on either side of the Boolean operator to be present for a match.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY3.png)

Query4: NestedQuery: Boolean OR

Requires that either term (or both terms) be present for a match.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY4.png)

Query5: NestedQuery: Boolean NOT

Requires that either term (or both terms) be present for a match.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY5.png)

Query6: NestedQuery: ConstantScoreBoost with ^

Constant score queries are created with <query_clause>^=, which sets the entire clause to the specified score for any documents matching that clause. This is desirable when you only care about matches for a particular clause and don’t want other relevancy factors such as term frequency (the number of times the term appears in the field) or inverse document frequency (a measure across the whole index for how rare a term is in a field).

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY6.png)

Query7: Fuzzy Search

Solr’s standard query parser supports fuzzy searches based on the Damerau-Levenshtein Distance or Edit Distance algorithm. Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match. To perform a fuzzy search, use the tilde ~ symbol at the end of a single-word term. For example, to search for a term similar in spelling to "roam," use the fuzzy search

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY7.0.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY7.1.png)

Query8: Proximity Search

A proximity search looks for terms that are within a specific distance from one another.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY8.png)

Query9: WildCardMultipleCharacter

The wildcard search: tes* would match test, testing, and tester. You can also use wildcard characters in the middle of a term. For example, te*t would match test and text. *est would match pest and test.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY9.png)

Query10: NumberRangeQuery

A range search specifies a range of values for a field (a range with an upper bound and a lower bound). The query matches documents whose values for the specified field or fields fall within the range. Range queries can be inclusive or exclusive of the upper and lower bounds. Sorting is done lexicographically, except on numeric fields.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/LAB1/DOCUMENTATION/TASK3/SOLR/QUERIES/Solr-QUERY10.png)

***Contribution for Solr: BHAVAZ AKULA***