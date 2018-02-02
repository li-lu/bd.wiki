# Technology Stack at Facebook
![Facebook Architecture](http://yanyuan.info/wp-content/uploads/2018/02/FacebookArchitecture.png)
![Facebook Architecture](http://yanyuan.info/wp-content/uploads/2018/02/FacebookPluginBackend.png)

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
## HTTP Proxying 
* [Varnish Cache](https://en.wikipedia.org/wiki/Varnish_(software))
## Storage
* [Haystack](https://code.facebook.com/posts/685565858139515/needle-in-a-haystack-efficient-storage-of-billions-of-photos/) - developed by Facebook --> bring low level optimization and append-only writes
## Messages
* Facebook uses its own architecture, persistent in HBase
## Chat
* Based on [Epoll](https://en.wikipedia.org/wiki/Epoll) server developed in Erlang and accessed using Thrift

## Resources
* 60,000 servers
* 300 TB of data in Memcached
* Hadoop and Hive cluster is made of 3000 servers 
* 100 billion hits per day, 50 billion photos, 3 trillion objects cached, 130 TB of logs per day as of July 2010

# Technology Stack at Uber