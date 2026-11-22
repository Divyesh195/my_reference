# AWS

## 1. EBS (Elastic Block Storage)

### Copy EBS from one AZ to another AZ with data

(1). Create a snapshot of a desired EBS volume.  (Tip :  If you can't pause writes to the volume, we recommend that you unmount the volume, from within the instance, before you create the snapshot. You can remount and resume writes once the snapshot enters the pending state.)

(2). Create a new EBS volume from snapshot and while creating choose desired AZ. 

(3). After that attach the volume to the EC2 instace running in that AZ and mount it to use data.

### Automate the backup of data using Lifecycle manager

Use Amazon Data Lifecycle Manager to automate the creation, retention, and deletion of EBS snapshots and EBS-backed AMIs. Creates snapshot of EBS volume at defined intervals and deletes after certain defined period. Useful in case of storing critical data.

## 2. EC2

EC2 allows you to launch virtual machines. EC2 is the backbone of the AWS because majority of AWS services use EC2 as their underlying servers, Eg. S3, RDS, DynamoDB, Lambada.

### AMIs 
AMI is a predefined configuration for a virtual machine, with number of CPUs, RAM, Network bandwidth, OS, etc.

### EC2 spot instances
Amazon EC2 Spot Instances let you use spare AWS compute capacity for up to a 90% discount compared to On-Demand prices. AWS can reclaim capacity with a 2-minute warning.


## 3. Elastic Beanstalk

Deploy source code, a Dockerfile, or a container image and Elastic Beanstalk provisions the infrastructure and keeps it scaled, patched, and healthy.



## 3. EFS (Elastic File storage)

### EFS is a fully managed, scalable network file system that allows multiple AWS servers to access the same files simultaneously.

Multiple EC2 instances can read/write the same files. <br>
Storage automatically grows and shrinks as files are added or deleted. <br>
Regional EFS stores data across multiple Availability Zones. <br>
Files remain available even after EC2 instances are terminated.


## 4. DynamoDB 

### DynamoDB is serverless NoSQL key/value and document database. It is designed to scale to billions of records with guaranteed consistent return of data in seconds.

## 5. DocumentDB

### Serverless, fully managed, MongoDB API-compatible document database service

 Amazon DocumentDB is compatible with MongoDB APIs and drivers so you can migrate applications, typically without application code changes or downtime.


## 6. ElastiCache

### Serverless, fully managed caching service delivering microsecond latencyperformance with full Valkey, Memcached, and Redis OSS compatibility

Offers zero infrastructure management, zero downtime maintenance, and instantscaling, handling billions of requests per second across hundreds of thousandsof customers.


## 7. AWS Aurora

### Unparalleled high performance and availability at global scale for PostgreSQL, MySQL, and DSQL

Aurora is a serverless, relational database service that is easy to use with zero infrastructure management, zero downtime maintenance, and instant scaling to any demand. Aurora offers 6x the throughput of PostgreSQL and MySQL, and is fully compatible with PostgreSQL and MySQL.


## 8. Security Groups vs NACLs

### NACL = Network Access Control Lists

NACL acts as a virtual firewall at the subnet level. Eg. Can block a specific IP address for abuse

Security groups acts as a firewall at instance level and implicitly denies all traffic. You can create only allow rules. Eg. Allow an EC2 instace on port 22 for SSH.


## 9. AWS Cloudfonrt

Amazon CloudFront is a global content delivery network (CDN) service by Amazon Web Services that caches and delivers static and dynamic web content, APIs, and video streams from edge locations closer to users