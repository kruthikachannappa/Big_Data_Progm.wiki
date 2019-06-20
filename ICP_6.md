Problem statement

1.Execute any 5 queries on the given Book and Films dataset 

Features:

1. Solr's data-driven schemaless mode when getting started and then lock it down when it's time for production.

2. Powerful Extensions : Solr ships with optional plugins for indexing rich content (e.g. PDFs, Word), language detection, search results clustering and more

Outputs:

BOOKS:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Books/ICP61stdatasetauthorjson.JPG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Books/ICP61stdatasetinstockxml.JPG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Books/ICP61stdatasetpricexml.JPG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Books/ICP61stdatasetseriesjson.JPG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Books/ICP61stdatasetauthorjson.JPG?raw=true)

Films:

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Films/1.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Films/2.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Films/3.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Films/4.PNG?raw=true)

![](https://github.com/kruthikachannappa/Big_Data_Progm/blob/master/ICP_6/Films/5.PNG?raw=true)

Configurations:

1.To generate a template instance directory, run the following command:

      solrctl instancedir --generate <Directory Location>

2. After you completing the configuration, you can make it available to Solr by running the following command, which uploads the contents of the instance directory to ZooKeeper:

     solrctl instancedir --create <collection_name> <Directory Location>

3. Create a collection using the following command:
     
    $ solrctl collection --create <collection_name> 


Limitations

1. Reconfiguration if the master is lost

2. Complicated load balance and management

References:

1. https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html

2. https://www.cloudera.com/documentation/enterprise/5-12-x/topics/search_deploy_search_solrcloud.html
