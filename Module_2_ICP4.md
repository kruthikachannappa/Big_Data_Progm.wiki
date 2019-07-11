Problem Statement:

1.Spark Streamingusing Log File Generator: Spark Streaming using log file generator. Use the instructions in the slides

2.Spark Streaming for TCP Socket: Write a spark word count program of Spark Streaming received from a data server 
  listening on a TCP socket.

Bonus:

3.Spark Streaming for Character Frequency using TCP Socket:

Output Example

Character Count =>List of Words (Distinct)

3=>[the, law, and, can, how]

Perform windows operation by specifying length/interval and Join operations (use any two datasets)

4.Inverted Index: Use the inverted index source code and apply window operation by specifying length/interval and join transformations (use any two datasets)

Features:

1. Spark streaming provides a feature called discretized stream or DStream that is a high-level abstraction

2. For high availability in production, Spark streaming uses ZooKeeper and HDFS

3. Spark streaming also supports machine learning and graph processing algorithms, and languages like Scala, Java, and 
   Python

Inputs and outputs:

1. log file generator: [file.py](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/file.py) and [streaming.py](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/streaming.py) are to be run together to generate the log files.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/screenshots/1_1.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/screenshots/1_2.PNG?raw=true)

2. Word count: inputs are taken from netcat command line and output is printed in the terminal.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/screenshots/2_!.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/screenshots/2_2.PNG?raw=true)

3. word frequnecy:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/screenshots/bonus_1.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/screenshots/bonus_11.PNG?raw=true)

4. join operations and window operation

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_4/screenshots/bonus_2.PNG?raw=true)

Configurations:

1. Enable telnet using "dism /online /Enable-Feature /FeatureName:TelnetClient"

2. configure netcat from this link 

https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat

Limitations:

1. Writing stream processing operations from scratch is not easy

References:

https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html
