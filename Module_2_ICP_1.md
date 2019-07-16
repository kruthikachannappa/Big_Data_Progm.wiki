Problem statement:

1. Perform word count with at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce 
   paradigm 

2. Secondary Sorting in Map Reduce

Features:

a. Swift Processing:high data processing speed of about 100x faster in memory and 10x faster on the disk

b.In-Memory Computation in Spark:Here the data is being cached so we need not fetch data from the disk every time 

c.Reusability:we can reuse the Spark code for batch-processing,

Inputs And Outputs:

1. wordcount using Spark-scala: [view code](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_1/src/main/scala/wordcount.scala)

input:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_1/screenshots/1_1.PNG?raw=true)

output:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_1/screenshots/1_2.PNG?raw=true)

2. Secondary sorting:[view code](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_1/src/main/scala/secondarysort.scala)

input:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_1/screenshots/2_1.PNG?raw=true)

output:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_1/screenshots/2_21.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_1/screenshots/2_22.PNG?raw=true)

Configurations:

1. check for java version(preferably>1.7),

2. Install PySpark(for Python)

3. Install intellij and install scala plugin to use it with scala.

Limitations:

1. No File Management System

2. No Real-Time Data Processing

3. Small Files Issue: since all data is kept in small zip files.

References:

* https://spark.apache.org/

