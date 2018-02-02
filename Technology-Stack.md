# Technology Stack at Facebook
Facebook developed [Apache Thrift](https://en.wikipedia.org/wiki/Apache_Thrift) and contribute it to open source.
Thrift is written in C++, but can create code for a number of language. 
To create Thrift service, one has to write Thrift files that describe it, generate the code in the destination language,write some code to start the server, and call it from the client. 

## Web Front
* Written in PHP - Facebook's HipHop compiler convert it to C++ and compiles it using g++/
## Business Layer
* Thrift - Some of these services are implemented in PHP, C++ or Java.
* * Java uses Facebook's custom application server - This is because the service layer is using Thrift, using Tomcat, or even Jetty, will have too high overhead with no significant added value.




# Technology Stack at Uber