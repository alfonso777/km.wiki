## Big Data Definitions
[Short Introduction to Realtime Analytics with Big Data: What, Why, How?](http://srinathsview.blogspot.com.br/2014/12/realtime-analytics-with-big-data-what.html)

Following Picture Summaries different tools and requirements.
![](https://qph.fs.quoracdn.net/main-qimg-9871d256b9971cfec4a49b5b8ab0777b)

### Architecture

https://github.com/mspnp/architecture-center/blob/master/docs/guide/architecture-styles/big-data.md
A big data architecture is designed to handle the ingestion, processing, and analysis of data that is too large or complex for traditional database systems.

![](https://github.com/mspnp/architecture-center/raw/master/docs/guide/architecture-styles/images/big-data-logical.svg?sanitize=true)

 Big data solutions typically involve one or more of the following types of workload:

- Batch processing of big data sources at rest.
- Real-time processing of big data in motion.
- Interactive exploration of big data.
- Predictive analytics and machine learning.

### Glossaries
https://github.com/zenkay/bigdata-ecosystem
http://bigdata.andreamostosi.name/



### Hadoop Ecosystem
* **Apache Hadoop**
An open source platform that allows for the distributed processing of large data sets across clusters of computers using a simple programming model. It is designed to scale up from single servers to thousands of machines, each offering local computation and storage. The platform particularly suited to large volumes of unstructured data such as Facebook comments and Twitter tweets, email and instant messages, and security and application logs.

* **Apache Spark**
An open-source data analytics cluster computing framework, originally developed in the AMPLab at UC Berkeley. It is built on top of the Hadoop Distributed File System and has much faster performance compared to MapReduce. It provides high-level APIs in Scala, Python and Java.

* **Storm**
It is a distributed, real-time computation system for processing large volumes of high-velocity data. Storm is extremely fast and can process over a million records per second per node on a cluster of modest size. Enterprises harness this speed and combine it with other data-access applications in Hadoop to prevent undesirable events or to optimize positive outcomes.

* **MapReduce**: 
It is a software framework that serves as the compute layer of Hadoop. MapReduce jobs are divided into two (obviously named) parts. The “Map” function divides a query into multiple parts and processes data at the node level. The “Reduce” function aggregates the results of the “Map” function to determine the “answer” to the query.

* **JobTracker**: the service within Hadoop which distributes MapReduce tasks to specific nodes in the cluster.

* **NameNode**: the core of the HDFS file system. The NameNode maintains a record of all files stored on the Hadoop cluster.

* **YARN**: a resource manager for Hadoop 2. YARN is short for “Yet another resource negotiator”.


### File system, Storage
* **HDFS**
The storage layer of Hadoop, is a distributed, scalable, Java-based file system adept at storing large volumes of unstructured data.

* **Amazon S3** 
Amazon S3 (Simple Storage Service) is a web service offered by Amazon Web Services (AWS). Amazon S3 provides storage through web services interfaces (REST, SOAP, and BitTorrent). 
It is a scalable, high-speed, low-cost, web-based cloud storage service designed for online backup and archiving of data and application programs. S3 was designed with a minimal feature set and created to make web-scale computing easier for developers.

SQL on Hadoop, some ofthe most popular options include: Apache Hive, Cloudera Impala, Presto(Facebook), Shark, Apache Drill, EMC/Pivotal HAWQ, Big SQL by IBM, ApachePhoenix (for H Base), Apache Tajo.

### Data base, Data warehouse
* **Hive**
It is a Hadoop-based data warehousing-like framework originally developed by Facebook. It allows users to write queries in a SQL-like language called HiveQL, which are then converted to MapReduce. This allows SQL programmers with no MapReduce experience to use the warehouse and makes it easier to integrate with business intelligence and visualization tools such as Microstrategy, Tableau, Revolutions Analytics, etc.
Gives non-programmers the ability to query and analyze data in Hadoop.  Is basically an abstraction layer on top of map-reduce and Tez.

Hive give relational access to data stored in Hadoop’s HDFS. So if you have huge data in HDFS and they are structured like tables in relational database then you can write SQL like queries to get results from data. This is also alternative to writing Java MapReduce that will take complex coding to get the same results than writing a SQL query. Usually data is processed by Pig, Spark etc and dump in HDFS and Hive is used to access results from that data using SQL

* **Hive vs. HBase**: They are both data stores for storing unstructured data. HBase is a NoSQL database used for real-time data streaming whereas Hive is not ideally a database but a mapreduce based SQL engine that runs on top of hadoop. Ideally comparing Hive vs. HBase might not be right because HBase is a database and Hive is a SQL engine for batch processing of big data. Instead of understanding Hive vs. HBase- what is the difference between Hive and HBase, let’s try to understand what hive and HBase do and when and how to use Hive and HBase together to build fault tolerant big data applications.

* **HiveQL (HQL)**: A SQL like query language for Hadoop used to execute MapReduce jobs on HDFS.

* **HUE**: A browser-based desktop interface for interacting with Hadoop.

* **HBase**
Hbase is NoSQL database for Hadoop. Hive can only access data in HDFS but it cannot modify data or insert new data. HBase provides very fast access to data in HDFS with write and updates.
It is a non-relational database that allows for low-latency, quick lookups in Hadoop. It adds transactional capabilities to Hadoop, allowing users to conduct updates, inserts and deletes. EBay and Facebook use HBase heavily.
hBase is a column family NoSQL database.  Its designed to read and write large column family values based on an indexed and sharded key. It provides real-time read /write facility to the user. Data can be stored in key value pairs.

* **Impala**: An SQL query engine with massive parallel processing (MPP) power, running natively on the Apache Hadoop framework. It shares the same flexible file system (HDFS), metadata, resource management and security frameworks as used by other Hadoop ecosystem components.


#### Other NoSQL DBs
* **NoSQL** A type of database that breaks from traditional relational database management systems using SQL. Popular No SQL databases include Cassandra, riak, MongoDB, etc.

* **Redis** 
It is an open-source **in-memory database** project implementing a distributed, in-memory key-value store with optional durability. Redis supports different kinds of abstract data structures, such as strings, lists, maps, sets, sorted sets, hyperloglogs, bitmaps and spatial indexes.

* **Cassandra** 
It is a high-performance, extremely scalable, fault tolerant (i.e., no single point of failure), distributed non-relational database solution. Cassandra combines all the benefits of Google Bigtable and Amazon Dynamo to handle the types of database management needs that traditional RDBMS vendors cannot support. DataStax is the leading worldwide commercial provider of Cassandra products, services, support, and training.

### ETL, ELT, Data Ingestion
* **Flume**
It was the main tool previously to ingest flat files, csv, etc, but has fallen out of favour and is often being replaced with HDF/NiFi now.

* **Sqoop**
It is primarily used to move data from an existing RDBMS to Hadoop (or vice versa). 
Sqoop is a connectivity tool for moving data from non-Hadoop data stores – such as relational databases and data warehouses – into Hadoop. It allows users to specify the target location inside of Hadoop and instruct Sqoop to move data from Oracle, Teradata or other relational databases to the target.

* **Pig**
Pig Latin is a Hadoop-based language developed by Yahoo. It is relatively easy to learn and is adept at very deep, very long data pipelines (a limitation of SQL.)

* **HCatalog**
It is a centralized metadata management and sharing service for Apache Hadoop. It allows for a unified view of all data in Hadoop clusters and allows diverse tools, including Pig and Hive, to process any data elements without needing to know physically where in the cluster the data is stored.

* **Nifi**

* **AWS Glue**

### Streamming
* **Kafka**
It is a distributed messaging system which can be used as a pub/sub model for data ingest, including streaming.


### Management, Workflow, Scheduling and Monitoring
* **Oozie**
It is a workflow processing system that lets users define a series of jobs written in multiple languages – such as Map Reduce, Pig and Hive -- then intelligently link them to one another. Oozie allows users to specify, for example, that a particular query is only to be initiated after specified previous jobs on which it relies for data are completed.

* **ZooKeeper**: 
Allows Hadoop administrators to track and coordinate distributed applications. It is a tool for configuring and synchronizing Hadoop clusters.

* **Ambari**
It is a web-based set of tools for deploying, administering and monitoring Apache Hadoop clusters. It's development is being led by engineers from Hortonworoks, which include Ambari in its Hortonworks Data Platform.

### Data Mining
* **Mahout**
It is a data mining library. It takes the most popular data mining algorithms for performing clustering, regression testing and statistical modeling and implements them using the Map Reduce model.

### Search
* **Solr** It is an elastic search tool and integrates well with Hadoop. It is used for document based searching into Text processing world . it indexes documents and provide you keyword search inside the document .  ElasticSearch is an extension of this technology with more advanced feature
 
### Formats
* **Avro**
It is a data serialization system that allows for encoding the schema of Hadoop files. It is adept at parsing data and performing removed procedure calls. It is a row-based storage format for Hadoop.

* **Parquet** 
It is a column-based storage format for Hadoop, that is, it can be used in any  Hadoop ecosystem like Hive, Impala , Pig, and Spark. It stores binary data in a column-oriented way, where the values of each column are organized so that they are all adjacent, enabling better compression. It is especially good for queries which read particular columns from a “wide” (with many columns) table since only needed columns are read and IO is minimized

### Others
* **Thrift** is an interface definition language and binary communication protocol used for defining and creating services for numerous languages.It forms a remote procedure call (RPC) framework and was developed at Facebook for "scalable cross-language services development". It combines a software stack with a code generation engine to build cross-platform services which can connect applications written in a variety of languages and frameworks, including ActionScript, C, C++,C#, Cappuccino, Cocoa, Delphi, Erlang, Go, Haskell, Java, Node.js, Objective-C, OCaml, Perl, PHP, Python, Ruby and Smalltalk.

RPC (Remote Procedure Call) is like calling a function, only that it is present remotely on a different server as a service. A service exposes many such functions/procedure to its client. And client requires some way to know what are the functions/procedures exposed by this service and what are their parameters.

This is where Apache Thrift comes in. It has its own "Interface Definition Language" (IDL). In this language you define what are the functions and what are their parameters. And then use Thrift compiler to generate corresponding code for any language of your choice. What this means, is that you can implement a function in java, host it on a server and then remotely call it from python.

Important work a framework like Thrift does is this -

    Provide a language agnostic Interface Definition Language
    A Compiler to compile this IDL to produce client and server code (in same or separate language as required)
    Compiler generated client code exposes a stub interfaces for these functions. The stub code converts the parameters passed to the function into a binary (serialized) format that can be transported on wire over network. This process is called marshaling. The generated client code never has the actual implementation of the function, hence its called a stub.
    At server, the developer use the Compiler generated server code, to actually implement these functions (i.e. write the actual functionality of the function). Generated server side code receives the binary encoded message from client, converts them back to the corresponding language objects and passes it to the developer implemented function. This is called as unmarshaling. In java for example the Compiler generated server code would be Interface that the developer will implement and also various other classes.
    Similarly the result of a function is converted to binary and send to client.


For parameters to the function, IDL defines its own set of data structure types like List, Map, Struct or Classes apart from native types like Int, String, Boolean, etc. These are then mapped to corresponding language implementations.

Thrift is similar to SOAP and CORBA. Since they both are used for RPC and provide their own IDL. CORBA and SOAP generally also has a service discovery broker as a middleware for exposing functions/methods to client. For thrift, we normally use Zookeeper for service discovery.

REST is different, because it does not have IDL, And uses HTTP Methods like GET, PUT and url patterns to call a remote function and pass parameters. Using HTTP methods and url semantics makes it also language agnostic.

Messaging queue is entirely different. Because it is mostly used in Publish/Subscribe model. Whereas RPC is Client/Server model.

In Publish/Subscribe, multiple publishers sends/add a serialized message on a queue. The message format is defined by the publisher and has complete control of it. Their definition is semantically associated to the queue on which they are published, but there is no strict checking for their structure. Subscriber, then knowing the kind of the message a queue will have, subscribes for those messages. Publishers dont know who are the client, and Subscribers dont know who are the producers of the message. They only know what kind of message to publish or consume respectively from a queue. The Publisher and Subscriber is responsible for knowing the right serializer and deserializer.
This is different in Client/Server RPC, since Client knows (in strict sense) what to pass and Server defines it. And also whom to pass.

Other library similar to Thrift is Protobuf and Avro.
Finagle by Twitter is one way to create Thrift based service, it also have support for Protobuf.
