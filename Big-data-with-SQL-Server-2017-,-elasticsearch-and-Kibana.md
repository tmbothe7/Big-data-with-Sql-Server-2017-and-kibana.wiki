
From SQL Server 2016, Microsoft introduced data science with SQL Server by integrating R language and R scripts into the SQL Server. This feature was named R services. With the release of SQL Server 2017, that service was renamed **Machine learning services (MLS)** allowing to run python or R scripts directly against data in SQL Server. Both languages can be used to transform and analyze data within SQL Server context.

I this first article, I will explain how Machine learning services can be used to extract data from SQL Server with python, then build JSON object and load to elasticsearch. In the second article, the data loaded can will be used to build dashboards and KPI to extract insights from data. 
To complete this article, you will need:
* An instance of SQL Server 2017 with Python Machine Learning installed
* A recent version of SQL Server Management Studio
* A working instance of elasticsearch
* A working instance of Kibana (This is just for the second part of the article)

## Download and Install the prerequisites

As this article is not a tutorial for SQL Server or elasticsearch installation, I will just reference some great articles I found useful to accomplish those task.
* SQL Server 2017 installation [here]( https://www.sqlshack.com/step-by-step-installation-of-sql-server-2017/). Just make sure to install **Machine learning Server**. ![sql installation](https://github.com/tmbothe7/Big-data-with-Sql-Server-2017-and-kibana/blob/master/installation.JPG)
* SQL Server Management Studio is usually installed with SQL Server, but if you want to install separately you can download [here](https://docs.microsoft.com/en-us/sql/ssms/sql-server-management-studio-ssms?view=sql-server-2017&OCID=AID739534_SEM_rVbtG7cB&MarinID=srVbtG7cB_340829462784_%2Bmanagement%20%2Bstudio_b_c__68566309356_kwd-328473332588_&viewFallbackFrom=sql-server-2017%3F)
* To install elasticsearch, follow the instructions [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started-install.html)
* To install Kibana, follow the instructions [here](https://www.elastic.co/guide/en/kibana/current/install.html)
* We will be extracting data from the Microsoft Sample database AdventureWorks2017, that can be downloaded and restore to SQL Server from [here](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-2017)

## Why ElasticSearch and Kibana?
### ElasticSearch 
Elastic search is a real-time distributed search and analytics, that is horizontally scalable. Schemaless and document-oriented, it does not impose any structure of data. All documents are stored in JSON format. Here are some key advantages of Elasticsearch.
* Schemaless, document-oriented
* **Searching**: Elasticsearch is great at searching, specially full-text search.
* **Analytics**: Elasticsearch supports a wide variety of aggregations for analytics. 
* **Rich client library support and the REST API**: Elasticsearch can be accessed from many languages such as client libraries available for Java, C#, Python, JavaScript, PHP, Perl, Ruby, and many more. This means it should be easy to integrate into many applications to fulfill your search and analytics needs.
* **Easy to operate and easy to scale**: Elasticsearch can run to a single node and can easily be scaled out to many nodes. It can run on tens or hundreds of commodity nodes instead of one extremely expensive server. Adding a node to an existing Elasticsearch cluster is as easy as starting up a new node in the same network, with virtually no extra configuration.
* **Near real-time**: Elasticsearch can index thousands of documents per second and make them immediately for search.
* **Fault tolerant**: On a many nodes cluster, Elasticsearch keeps running when a node fails by replicating all data to available nodes.
### Kibana
Kibana is an open source software, a good tool for creating different visualizations, charts, maps, histograms. By integrations different visualizations together, we can create very powerful dashboards. It is very easy to access and query Ekasticsearch data from Kibana.  

## Enable Machine Learning Services in SQL Server 
After installing the SQL Server 2017 from the steps above, we should enable running R and Python scripts as it is disabled by default.
* Start SQL Server Management Studio and connect to the SQL Server 2017 instance
* Run the script below to change the configuration.
<p>sp_configure 'external scripts enabled',1</p>
<p>GO </p>
<p>RECONFIGURE </p>
<p>GO </p>

Then we can make sure our installation is successful. Still, in SQL Server Management Studio, run the script below:
![](https://github.com/tmbothe7/Big-data-with-Sql-Server-2017-and-kibana/blob/master/PythonVersion.JPG)   
In my environment, this displays:
`3.5.2 |Continuum Analytics, Inc.| (default, Jul  5 2016, 11:41:13) [MSC v.1900 64 bit (AMD64)]`
this means python version 3.5.2 is installed in my environment.
## Extracting Data from SQL Server and Load into Elasticsearch

### SQL Query
We will be using this simple SQL query to extract data from the AdventureWorks database. We will not be going through the detail of the query and the choice of attributes as we will go over in the second article while showing the insights deriving from the data. 
![](https://github.com/tmbothe7/Big-data-with-Sql-Server-2017-and-kibana/blob/master/Sqluery.JPG)

The full stored procedure **(sqlElasticSearchLoad.sql)** to load the data can be downloaded [here](https://github.com/tmbothe7/Big-data-with-Sql-Server-2017-and-kibana). But we will step through the code to explain some design choices.

### Python Code
First of all, for the python code to work, we have to install the **Elasticsearch** library in the SQL Server installation folder. In my environment, it is **C:\Program Files\Microsoft SQL Server\MSSQL14.MSSQLSERVER\PYTHON_SERVICES\Scripts**. 
* Open a windows command prompt in administrator mode and type `pip elasticsearch install`.
![](https://github.com/tmbothe7/Big-data-with-Sql-Server-2017-and-kibana/blob/master/elasticPrompt.JPG).
You will get an appropriate message when the installation is done. In my case, it was already installed. 

![](https://github.com/tmbothe7/Big-data-with-Sql-Server-2017-and-kibana/blob/master/pythonScript.JPG)
Above is the python script that will load our data into Elasticsearch
* From line 13 through 17 we import different library used
* on line 19, we instantiate the elasticsearch cluster running on our local machine on port 9200. Change the server name accordingly.
* Line 21 defines the input data frame which is our SQL Query define above. 
* In line 22, I have noticed that there is not a friendly way to convert dates from SQL Server to python, therefore, I include the lambda expression to convert the date in python that elasticsearch will recognize. 
* In line 26, the filterKeys function defines a dictionary that associate to each attribute in the document its value.
* Here we are not batching results coming from SQL Server since the data return can be very huge and fill the memory, we define a generator that will generate documents sequentially to avoid memory corruption.
* In line 38, we bulk insert our documents to elasticsearch in a chunk=1000.

![](https://github.com/tmbothe7/Big-data-with-Sql-Server-2017-and-kibana/blob/master/runquery.JPG)

This last statement just combines the Query and the python script and submit to the Machine Learning engine.
