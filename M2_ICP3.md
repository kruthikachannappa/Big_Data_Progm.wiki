Problem statement:

Part –1:

1.Import the dataset and create data frames directly on import. 

2.Save data to file.

3.Check for Duplicate records in the dataset.

4.Apply Union operation on the dataset and order the output by CountryName alphabetically.

5.Use Groupby Query based on treatment.

Part –2:

1.Apply the basic queries related to Joins and aggregate functions (at least 2)

2.Write a query to fetch 13th Row in the dataset. 

Features:

* Dataframes are Distributed in Nature, which makes it Fault Tolerant and Highly Available Data Structure.

* Lazy evaluation is an evaluation strategy which holds the evaluation of an expression until its value is needed.

* Dataframes are Immutable in nature

inputs and outputs:

1. Read the csv file. 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/1.PNG?raw=true)

2. Drop duplicate elements

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/2.PNG?raw=true)

3. union between partitioned datasets

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/3.PNG?raw=true)

4. GroupBY

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/4.PNG?raw=true)

5. Join and groupby with aggregation

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/5.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/5_1.PNG?raw=true)

6. 13th row

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/6.PNG?raw=true)

7. Bonus

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/bonus.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/Module_2/ICP_3/Screenshots/bonus_1.PNG?raw=true)

configurations:

1. create a session to configure the spark environment and set the path.

spark = SparkSession.builder.appName("Python Spark SQL basic example").config("spark.some.config.option", "some-value").getOrCreate()

Limitations:

*  It is not type safe.

* Domain object cannot be regenerated from it.

References:

* https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame

