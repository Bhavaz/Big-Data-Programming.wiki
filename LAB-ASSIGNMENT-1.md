# Title: Big Data Programming Lab Assignment#1

TEAM 3 :>

AHAMED RAZIUDDIN
DINESH KUSAM
BHAVAZ AKULA
ALEX ACSENVIL

This is the lab exercise for Big Data Programming course. There are 3 tasks in this lab to be executed.

Task 1: Implementing a MapReduce algorithm to find mutual friends on Facebook.
For this task, we are taking an adjacency matrix as input. At the initial stage, we are taking a list of person's and their friends list. The friend's list is sent to the record reader and map stage sorts out the friends of two persons at an instance using the principle of one to many in the alphabetical order. In the map output, the two friends are taken as a key and their mutual friends are retrieved as a value pair. Once the map phase is successfully completed, then in the sorting phase the friends are sorted in the alphabetical order. The output is displayed as an adjacency matrix or the list of friends and their mutual friends in the alphabetical order.

Diagrammatic representation of the MapReduce algorithm implemented and its stages.



We are using a jar file and feeding it to Hadoop:



Output file:



Contributions for Task1: AHAMED RAZIUDDIN

Task2: Counting and Summing
In this task, we are giving two text files as input. We are creating the separate java files for Map, Counting and Decrease. We are exporting a jar file into the local and putting the two input files into HDFS. Then we are feeding the jar to Hadoop. For this task, we have implemented the algorithm similar to the word count frequency, we are taking the input from the multiple files and writing the output into the multiple files. MapReduce job gives two output files which contain a list of the words and their frequency or count.

Logic: Task2:


Images:







Contribution for task2: DINESH KUSAM

Task3: HIVE Usecase.

For this task, we have chosen the Super Heroes Dataset which was provided. There are two CSV files in the dataset directory. We have created two tables by name heroinfo and heropowers table and joining them.

Creating table heropowers:



Loading the data into the table:



Query1: Select



Output:



Query2:



Query3:



Query4:



Output:



Query5:



Query6:





Query7:



Query8:



Query9:



Query10:



Task3: Solr

For this task, we have chosen heroes_information.csv from the same superhero dataset. Here we have created a collection by name superheroes2 and edited the schema and added the dynamic fields which are required.

Creating a Solr superheroes2 collection:



Editing the schema and adding the dynamic fields:



Uploading the document on Apache Solr cluster:



Query1: Basic Search

In the query we are searching for a keyword "Batman", the output displayed will the row containing the keyword or superhero name Batman.



Query2: NestedQuery: Boolean +

In this query, we are using the boolean operator +, which requires both the terms in the search query to be present in the file.



Query3: NestedQuery: Boolean AND

Requires both terms on either side of the Boolean operator to be present for a match.



Query4: NestedQuery: Boolean OR

Requires that either term (or both terms) be present for a match.



Query5: NestedQuery: Boolean NOT

Requires that either term (or both terms) be present for a match.



Query6: NestedQuery: ConstantScoreBoost with ^

Constant score queries are created with <query_clause>^=, which sets the entire clause to the specified score for any documents matching that clause. This is desirable when you only care about matches for a particular clause and don’t want other relevancy factors such as term frequency (the number of times the term appears in the field) or inverse document frequency (a measure across the whole index for how rare a term is in a field).



Query7: Fuzzy Search

Solr’s standard query parser supports fuzzy searches based on the Damerau-Levenshtein Distance or Edit Distance algorithm. Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match. To perform a fuzzy search, use the tilde ~ symbol at the end of a single-word term. For example, to search for a term similar in spelling to "roam," use the fuzzy search





Query8: Proximity Search

A proximity search looks for terms that are within a specific distance from one another.





Query9: WildCardMultipleCharacter

The wildcard search: tes* would match test, testing, and tester. You can also use wildcard characters in the middle of a term. For example, te*t would match test and text. *est would match pest and test.



Query10: NumberRangeQuery

A range search specifies a range of values for a field (a range with an upper bound and a lower bound). The query matches documents whose values for the specified field or fields fall within the range. Range queries can be inclusive or exclusive of the upper and lower bounds. Sorting is done lexicographically, except on numeric fields.



Contribution for Solr: BHAVAZ AKULA