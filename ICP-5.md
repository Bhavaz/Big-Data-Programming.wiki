# Title: Sqoop Introduction

Sqoop is a tool designed to transfer data between Hadoop and relational database servers. It is used to import data from relational databases such as MySQL, Oracle to Hadoop HDFS, and export from the Hadoop file system to relational databases.

## Why Sqoop?

Many organizations deploy Hadoop to analyze a vast stream of information. When Big Data storages and analyzers of the Hadoop ecosystem came into the picture. We need some tool to import and export from big data storages to the external world. Here, Sqoop occupies a place in the Hadoop ecosystem to provide feasible interaction between the relational database server and Hadoop’s HDFS

## Sqoop Features:

Allows data imports/exports
Parallelize data transfer
Copies data quickly
Makes data analysis more efficient
Mitigates excessive loads In today's class, we're going to perform a few basic operations like import, export, and word count in the hive.

1.Firstly we are logging into the MySQL server in the Cloudera cluster and we are listing the databases and tables available in the Cloudera's MySQL server.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/1.mysql.png)


2.Now we are creating a database by name sqoop and then we are creating a table with a name acad. Then we are inserting values into the table and performing a select operation to retrieve values from the table to make sure if the values were properly inserted into the table or not.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/2.create%20DB.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/3.create%20acad%20table.png)

3.Sqoop import from RDBMS to HDFS.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/4%20import%20sqoop%20to%20aced%20table.png)

As there is not much data to transfer, there is only one split on the data and we are specifying only one mapper, hence we can see only one map-reduce job.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/4.1.png)

Once the Sqoop import is complete, we need to make sure if the transfer was successful to the target directory. Below is the output image for the reference.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/4.2.table%20aced%20in%20hdfs.png)

4.Now we are performing import-all-tables command and importing all the tables from the retail_db database into HDFS. As there are many tables under retail_db database and we have mentioned --m as 1, it takes one map-reduce job for each table to be transferred into HDFS.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/5.Persons%20table.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/6.import-all-tables.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/6.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/6.2%20ouput%20after%20import%20all%20tables.png)

5.Now we are creating Persons1 schema in mysql and will export Persons data from hive.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/7.schema%20of%20Persons1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/8.Export%20Persons.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/8.1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/8.2%20output%20for%20export.png)

6.Now we are using table-schema.hql

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/9.table-schema.hql.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/9.1%20hive%20-f%20.hql.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/9.2.png)

7.Creating hive table and exporting it to SQL.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/10.%20create%20table%20a1.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/10.1%20inserting%20values%20in%20table.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/10.2%20a1%20table%20in%20mysql.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/10.3%20a1%20in%20hive.png)

8.Computing statistics of a table in Hive: Statistics such as the number of rows of a table or partition and the histograms of a particular interesting column are important in many ways. One of the key use cases of statistics is query optimization. Statistics serve as the input to the cost functions of the optimizer so that it can compare different plans and choose among them. Statistics may sometimes meet the purpose of the users' queries. Users can quickly get the answers for some of their queries by only querying stored statistics rather than firing long-running execution plans.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/HiveStatistics.png)

9.Performing word count in Hive on stocks table. We are splitting the date column by '-', as there are no other columns with separators. Here we are using a lateral view to enable the use of a table-valued function (explode) which takes the list that comes out of split function and outputs a new row for every value. Also, we are using a split function to and separating the date column data using '-' as a separator.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/HiveWordCount.png)

10.Identifying patterns in Hive:
The Hadoop Hive regular expression functions identify precise patterns of characters in the given string and are useful for extracting a string from the data and validation of the existing data, for example, validate the date, range checks, checks for characters, and extract specific characters from the data. Here we are retrieving the data with patterns having a %-% in the data. In stocks data, the date column has data with '-'. So when we are retrieving data where the date column has a - pattern.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP5/DOCUMENTATION/HiveIdentifyingPatterns.png)