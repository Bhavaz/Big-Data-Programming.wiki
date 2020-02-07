# Lesson 2: Hadoop Distributed File System, MapReduce, and BigData Applications


In this lesson, we are going to discuss Hadoop MapReduce and Hadoop Distributed File System (HDFS) problem statement: 1. Counting the frequency of words in the given input with MapReduce algorithm: Using the wordcount doing the odd-even count in Cloudera eclipse.

Steps to follow:

You can use your own IDE. Here I used Eclipse Luna which is already there in Cloudera Hadoop distribution.
Open Eclipse--> Click on New--> Java Project--> Name the project--> click finish. Here I'm creating a project by name BigDataProgramming, under that I'm creating a subdirectory by name ICP2, under that I'm creating 3 java programs by name WordCount.java, NumberCount.java, and CharFreq.java. Then we need to import the required packages.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-04%20at%204.57.38%20PM.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/starts%20with%20a%20code.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-07%20at%201.07.10%20AM.png)

3.Then we need to export the jar files from Eclipse to local and we need to copy the relevant text input files to HDFS

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-04%20at%204.58.24%20PM.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-04%20at%204.58.36%20PM.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-04%20at%204.58.42%20PM.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-04%20at%204.59.12%20PM.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-07%20at%2012.58.19%20AM.png)



4.After successful execution of map and reduce jobs, output files are created in the relevant directories in HDFS.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Input%20text.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/mapreduce%20execution.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/mapreduce%20exec%201.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/starts%20with%20a%20exec.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-07%20at%2012.59.11%20AM.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-07%20at%2012.59.30%20AM.png)

5.Viewing the input and output files in the HUE file browser

Input Text file

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Hue%20Input.png)

WordCount Output

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Hue%20WordCount%20OP.png)

Words with start with A output

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Hue%20Starts%20with%20a%20OP.png)

Displaying Prime numbers (Bonus)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/ICP2/Documentation/Screen%20Shot%202020-02-07%20at%201.02.30%20AM.png)
