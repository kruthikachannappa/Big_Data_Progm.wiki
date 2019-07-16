Problem statement:

Part –1:
1. Import the dataset as a csv file and create data frames directly on import than create a graph out of the data frame 
   created.

2. Concatenate chunks into list & convert to DataFrame

3. Remove duplicates

4. Name Columns

5. Output DataFrame

6. Create vertices

7. Show some vertices

8. Show some edges

9. Vertex in-Degree

10. Vertex out-Degree

11. Apply the motif findings.

source code: [view code](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/src/main/scala/SparkGraphFrame.scala)

Bonus:

1. Vertex degree

2. what are the most common destinations in the dataset from location to location.

3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a 
   pure trip sink. A station where trips end at but rarely start from.

4. Save graphs generated to a file.

Features:

1. Flexibility: Spark GraphX works with both graphs and computations.

2. Speed: Spark GraphX provides comparable performance to the fastest specialized graph processing systems.

3. Growing Algorithm Library: We can choose from a growing library of graph algorithms that Spark GraphX has to offer. 

Inputs And Outputs:

1. Schema of the data 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/schema.PNG?raw=true)

2. concatenated columns and removing duplicate values

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/2.PNG?raw=true)

3. 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/3.PNG?raw=true)

4. 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/4.PNG?raw=true)

5. 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/5.PNG?raw=true)

6.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/6.PNG?raw=true)

7. 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/7.PNG?raw=true)

Bonus:

1.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/bonus_1.PNG?raw=true)

2.  

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/bonus_2.PNG?raw=true)

3.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/bonus_3.PNG?raw=true)

4.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/bonus_4.PNG?raw=true)



Configurations:

1. download the jar file and place it in the project directory 

2. update the same version in the build.sbt file


Limitations:

1. Apache Spark GraphX is based on Spark’s RDD’s. RDDs are immutable.

2. Apache Spark GraphX is ment to execute graph statistical functions such as PageRank. It is not ment to store and query 
   information such as names and addresses.

3. It doesn't support interactive web based user interface


References:

https://spark.apache.org/docs/latest/graphx-programming-guide.html

