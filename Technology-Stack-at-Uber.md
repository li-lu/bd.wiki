[LIDAR](https://www.bloomberg.com/news/articles/2017-02-24/google-and-uber-are-fighting-over-lidar-technology-what-is-it) is a radar-like system that uses lasers instead of radio waves to build a 3-D image of the surrounding landscape.

[Jaeger](https://jaeger.readthedocs.io/en/latest/)  is a distributed tracing system released as open source by Uber Technologies. It is used for monitoring and troubleshooting microservices-based distributed system. 
Backend components implemented in [Go ](https://www.tutorialspoint.com/go/index.htm) 1.9

[Celery/Python](http://www.celeryproject.org/) is an asynchronous task queue/job queue based on distributed message passing.	It is focused on real-time operation, but supports scheduling as well.

[Amazon EMR](https://aws.amazon.com/emr/) provides a managed Hadoop framework 

[Vertica](https://www.vertica.com/) is designed for use in data warehouses and other big data workloads where speed, scalability, simplicity, and openness are crucial to the success of analytics. 


[Uber’s technical stack](http://www.computepatterns.com/824/ubers-technical-stack-architecture/)

Uber follows micro services architecture catering to mobile and web apps. Here goes the key technologies in the stack. Please visit the links given under references for comprehensive listing.

APIs
Multiple levels of APIs such as web, business layer.
User interfacing APIs are primarily written in NodeJS.
Mapping services provides ETA prediction, location auto complete, etc.
 Apps

Native mobile apps .
Web – ReactJS based.
Storage & analytcis
Temporary data such as location information – Cassandra clusters.
Permanent data such as trip information – Schemaless (In-house sustomization of MySql).
Datawarehouse for analytics – Hadoop ecosystem.
Redis for caching and queuing.
Storm, splunk for analytics.
Infrastructure
Hybrid cloud leveraging multiple cloud providers and in-house data centers.
Datacenter OS – Mesos.
Containers – Docker run on Mesos.
NGINX font ends the requests from users (SSL termination happens here).
HAProxy for load balancing.
Webserver based on ExpressJS.
Log analytics
Kafka clusters, archived in to hadoop warehouse.
Searching and visualization – elastic search, Logstash and Kibana.
Configuration Management
Source code repos – Github for open source projects. Phabricator for in-house dev, code review, etc.
Jenkins for continious integration.
Puppet for configurations.
APM (Applicaton Performance Monitoing)
Nagios.
Devops
Terraform for provisioning (Infrastructure as code).
Programming languages
NodeJS
Python
Java
Google Go.
References
https://eng.uber.com/tech-stack-part-one/
https://eng.uber.com/tech-stack-part-two/
Related posts
 Software Architecture and Software Design
 Write-up on scalable web architecture
 How Google Does Planet-Scale Engineering for Planet-Scale Infra
 The Dollar Shave Club Architecture
 Real-time message processing systems