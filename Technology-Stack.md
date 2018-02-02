# Technology Stack at Facebook
Facebook developed [Apache Thrift](https://en.wikipedia.org/wiki/Apache_Thrift) and contribute it to open source.
Thrift is written in C++, but can create code for a number of language. 
To create Thrift service, one has to write Thrift files that describe it, generate the code in the destination language,write some code to start the server, and call it from the client. 

## Web Front
* Written in PHP - Facebook's HipHop compiler convert it to C++ and compiles it using g++/
* [BigPipe ](https://github.com/bigpipe/bigpipe) - Created by Facebook
## Business Layer
* Thrift - Some of these services are implemented in PHP, C++ or Java. Java uses Facebook's custom application server - This is because the service layer is using Thrift, using Tomcat, or even Jetty, will have too high overhead with no significant added value.
## Persistence Layer
* MySQL
* [Memcached](https://en.wikipedia.org/wiki/Memcached) - It is used as cache for MySQL as well as general purpose cache
* Hadoop HBase
## Offline Processing
* Hadoop 
* Hive
## Data Aggregation and Streaming
* [Scribe](https://github.com/facebookarchive/scribe/wiki) --> [Sribe-HDFS](http://hadoopblog.blogspot.com/2009/06/hdfs-scribe-integration.html) --> HDFS --> MapReduce




# Technology Stack at Uber