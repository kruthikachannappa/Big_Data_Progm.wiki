Problem statement:

Demonstrate the cassandra querries by creating the table,copying the data from local into table and manipulating the data.

Features:

1. It is an open-source tool.

2. Apache Cassandra follows peer-to-peer architecture. Therefore, there is no single point of failure

3. Elastic Scalability is one of the biggest advantages. That is, you can easily scale-up or scale-down the cluster in Cassandra.

Input and outputs:

a. Create the table using the following query:

CREATE TABLE employee (employee_id int PRIMARY KEY, department text, lastname text, years_with_company int,salary int, jobtitle text, hiredate date, managerId int);

b. Copy the data into the table from local:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP7/screenshots/import%20file.PNG?raw=true)



1.List the empno, ename,jobtitle,and hiredate of employee from the employee table.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP7/screenshots/%231.PNG?raw=true)

2.List the name,salary of the employees who are clerks.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP7/screenshots/%232.PNG?raw=true)

3.List the name,job,salary of every employee joined on ‘november 06,1999’

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP7/screenshots/%233.PNG?raw=true)

4.List name and annual salary of all the employees.

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP7/screenshots/%234.PNG?raw=true)

5.List the department name & deptno for departments having deptno.>=20

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP7/screenshots/%235.PNG?raw=true)

6.Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP7/screenshots/%236.PNG?raw=true)

Configurations:

1. Download the latest Cassandra version from Apache Cassandra website >set the Cassandra path till "/bin" in 
   environmental variables.

2. check for java version and python version(preferably 2.7).

3. open "cmd" in Administrator mode, and execute "cassandra.bat -f" under cassandra /bin folder.

4. open another "cmd" and execute "cqlsh" and start executing the commands.

Limitations:

1. There is no cursor support, so large resultsets must be manually paged.

2. No join or subquery support, and limited support for aggregation

3. All data for a single partition must fit (on disk) on a single machine in the cluster.

References:

https://wiki.apache.org/cassandra/

