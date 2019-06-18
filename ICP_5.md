Problem statement

1.Use Sqoop to import and export mySQL Tables to HDFS.

2.Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases

3.Perform three queries from databases

      a. WordCount

      b. statistics

      c. Pattern Identifier

Features:

1.Connectors for all major RDBMS Databases.

2.Full data upload to multiple databases using single command

Inputs:

#1 a. import from Mysql to hdfs

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/Mysql_tablecontents.JPG?raw=true)

#1 b.export from hdfs to mysql

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/Export_data.JPG?raw=true)

#2 a import tables to relational database through HIVE using Sqoop

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/Hive_import_data.JPG?raw=true)

#2 b export tables to relational database through HIVE using Sqoop

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/2b.JPG?raw=true)

#3 Datasets are already provided.

Outputs

#1 a. import from Mysql to hdfs

sqoop import --connect jdbc:mysql://localhost/Test --username root --password cloudera --table student_info --m 1
--target-dir /sqoopimports/ --as-textfile 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/Sqoop_imports.JPG?raw=true)

#1 b. export from hdfs to mysql

sqoop export --connect jdbc:mysql://localhost/Test --username root --password cloudera --table college_info 
--export-dir /sqoopfiles/export_files

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/mysql_exported_data.JPG?raw=true)

#2 a. import tables to relational database through HIVE using Sqoop

sqoop import --connect  jdbc:mysql://localhost/Test --username root --password cloudera --table Indian_company  --target-dir /hivei/imports.txt --hive-import --create-hive-table --hive-table default.indiancompany -m 1 

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/Hive_import_data.JPG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/hive_hdfs.JPG?raw=true)

#2 b export tables to relational database through HIVE using Sqoop

sqoop export --connect jdbc:mysql://localhost/Test --username root --password cloudera --table exported 
--export-dir /hive/* --driver com.mysql.jdbc.Driver

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/hive_export_op.JPG?raw=true)

#3 a.pattern identifier

sqoop import --connect jdbc:mysql://localhost/Test --username root --password cloudera --query "SELECT *  FROM shakspear WHERE All_lines  LIKE '%__c%' AND  \$CONDITIONS" --m 1  --target-dir /pattern/identifier.txt --hive-import --create-hive-table --hive-table default.optimizer -m 1

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/wordcount_op.JPG?raw=true)

#3 b

sqoop import --connect jdbc:mysql://localhost/Test --username root --password cloudera --query "SELECT All_lines, wordcount(All_lines) as "Words" from shakspear WHERE  \$CONDITIONS" --m 1  --target-dir /shakspear/wordcount.txt --hive-import --create-hive-table --hive-table default.shakspear -m 1

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/identifier_op.JPG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/identifies_op_hive.JPG?raw=true)

#3 c. Statistics

hive>ANALYZE TABLE shakspear COMPUTE STATISTICS;

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_5/Screenshot/statistics.JPG?raw=true)

Configurations:

1. Mysql is to be downloaded and path is to be set.

2. since sqoop already provides connectors to all databases and cloudera has direct access to all of them,there is no much 
   requirement for configuration.

Limitations

1. Sqoop cannot be paused and resumed. It is an atomic step. If it is failed we need to clear things up and start again.

2. It uses a JDBC connection to connect with RDBMS based on data stores, and this can be inefficient and less performance.

References:
1. http://sqoop.apache.org/

2. https://www.tutorialspoint.com/sqoop/index.htm

3. https://hortonworks.com/apache/sqoop/#section_1
