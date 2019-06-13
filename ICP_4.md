Problem Statements:

1. Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details.

2. Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details.

3. Split the Petrol or Olympics Data and perform a meaningful Join Operation on the Data.

4. Use where clause as a condition in both Data.

Features:

1. MapReduce processes are run hassle free without much coding but with simple HIVEQL queries.

2. easier accessing of hdfs data since it is not procedural flow.


Input:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/PersonTable.png?raw=true)

Petrol Querys:

Query1: 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Petrol_Q1.jpg?raw=true)

Query2: 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Petrol_Q2.jpg?raw=true)

Query3: 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Petrol_Q3.jpg?raw=true)

Query4: 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Petrol_Q4.jpg?raw=true)

Petrol Querys:

Query1: 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Olympic_Q1.jpg?raw=true)

Query2: 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Olampyic_Q2.jpg?raw=true)

Query3: 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Olympic_Q3.jpg?raw=true)

Query4:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Olympic_Q4.jpg?raw=true)

Query5: 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_4/ScreenShots/Olympic_Q5.jpg?raw=true)

Configurations:

Two methods to access HIVE:

_Method 1_

1. Open HIVE from the terminal by giving the command "hive" and start writing the commands.

_Method 2_

1. Launch Cloudera Manager Express using the command in terminal "/sudo/home/cloudera/cloudera-manager --Express --force"
2. Open Cloudera manager from the web browser and start all the services.(Check for the green circles behind all services)
3. start writing HIVE commands.

Limitations:

1. Query Manipulations are not flexible using hive.

2. Nulls and NULL values handling is complicated.

References:

https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html

https://hive.apache.org/