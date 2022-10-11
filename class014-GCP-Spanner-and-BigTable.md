# Spanner  
- relational database 

Spanner is used by the industries who receive the data in milliseconds. It is used fintech companies 
https://cloud.google.com/spanner/docs/create-query-database-console


IT supports 2 dialects → SQL and postgre sql dialects 

Similar to your cloud sql dbs but it is more on to handle large amounts of data.
It provides you the point in time recovery (PITR)

# Compute Cost 
Pricing is very high → 0.90 $ per node per hour.  Regional pricing 
Multi- regional pricing → 3.00$ per hour per node 

# Database cost 
Regional → 0.30$ per gb per month 
Multi regional → 0.50% gb per month 

# Backup cost 
Regional - 0.10$ per gb per month 
Multi regional - 0.30$ per gb per month 

Cloud sql → TBs, 
Spanner → PBs
It is highly consistent upto 99.999% 
BT - no sql database (time series database) 

# How to create a spanner instance
Create a  project 
Enable spanner API
Create spanner instance
Create database instance
Create tables 

# How to create a database 
How to create a schema
Insert and modify the data 
How to run a query 

# Cloud BigTable 
It stores a large amount of data in key value pairs. Fully managed nosql database for analytical processing and operational workload. 

High throughput and low latency 
Cluster resize without downtime 

To use command line the you should install cbt → 
gcloud components install cbt #cloud big table 

How to create the instances 
GUI 2. Gcloud 3. Cbt 

