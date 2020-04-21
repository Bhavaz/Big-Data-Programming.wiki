Name : Bhavaz Akula

Class ID : 3

Aim :
Spark Streaming using Log File Generator.
Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
Spark Streaming for Character Frequency using TCP Socket.
Procedure :
Spark Streaming using Log File Generator.
Here, lorem.txt is considered as input and file.py is used for generating and creating log files from this text file.

Input :

 ![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/task1/file.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/task1/streaming.png)

Output :
Execute streaming.py file and file.py simultaneously which generates the log files and saves them in the log folder.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/task1/log%20file%20creation%20.png)

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/task1/task%201%20op.png)
   
Spark Streaming for TCP Socket.
Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/task2/wordcount.png)

Output :
Initially, start the port 6000 using the netcat command in cmd and then execute the wordcount.py program.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/task2/wordcount%20ter%20ip.png)

Then, any lines typed in the terminal running the netcat server will be counted and printed as output every second.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/task2/wordcount%20op.png)

Spark Streaming for Character Frequency using TCP Socket.
This is similar to the previous part of this ICP, the only difference is that in the first part we count the words, but here we count the individual characters.

Input :

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/bonus/characterfreg.png)

Output :
Initially, start the port 7000 using the netcat command in cmd and then execute the characterfreq.py program.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/bonus/bonus%20ter%20ip.png)

Then, any lines typed in the terminal running the netcat server will be counted and printed as output every second.

![](https://github.com/Bhavaz/Big-Data-Programming/blob/master/SICP4/DOCUMENTATION/bonus/bonus%20op.png)

References :
https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html