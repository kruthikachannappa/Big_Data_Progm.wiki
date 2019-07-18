Problem statement:

Part –1:

1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2.Triangle Count

3.Find Shortest Paths w.r.t. Landmarks

4.Apply Page Rank algorithm on the dataset.

5.Save graphs generated to a file.

Bonus:

1.Apply Label Propagation Algorithm

2.Apply BFS algorithm

Features:

1. Flexibility: Spark GraphX works with both graphs and computations.

2. Speed: Spark GraphX provides comparable performance to the fastest specialized graph processing systems.

3. Growing Algorithm Library: We can choose from a growing library of graph algorithms that Spark GraphX has to offer. 

Inputs And Outputs:

1. Schema of the data 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/schema.PNG?raw=true)

2. Triangle count

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_6/Screenshots/2.PNG?raw=true)

3. Shortest Paths w.r.t. Landmarks

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_6/Screenshots/3.PNG?raw=true)

4. Page Rank algorithm

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_6/Screenshots/4.1.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_6/Screenshots/4.2.PNG?raw=true)

5. Save graphs generated to a file.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_5/screenshots/bonus_4.PNG?raw=true)

Bonus:

1. Label Propagation Algorithm

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_6/Screenshots/bonus-1.PNG?raw=true)

2. BFS algorithm

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_6/Screenshots/bonus-2.PNG?raw=true)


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




