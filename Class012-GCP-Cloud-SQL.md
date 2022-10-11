https://cloud.google.com/sql/docs/introduction

# What is Cloud SQL?
Virtual db service provider. You don't need to rely on physical DBs. Everything can be done by cloud sql. 
Cloud Sql manages your Database and you just manage your data. 

Example → mysql, postgreSQL and MS server sql

# Use cases for Cloud SQL
CLoud sql is an alternative for local mysql, postgreSQL and MS server sql. To spend less time managing your databases. Most of the computer service uses the cloud sql. Eg - compute instances, app engines instances and other services. 

# What Cloud SQL provides
Backups
High availability failover
Network connectivity 
export/import
Monitoring
Logging
Maintenance and updates 

# What is a Cloud SQL instance?
Each Cloud SQL instance is powered by a VM which runs on GCP. Each VMs operate the database program , mysql, postgre sql or sql servers. Highly available instances.

Databases are stored in persistent disks. 

# Cloud SQL pricing
Pricing depends upon :-
How much storage you provision , GB per month
How many CPUs you select for the cloud sql instances 
How much memory you select for cloud sql instances 
Where you choose to host your data
How much traffic leaves your instances 
How many IP addresses you assign and use.


# Steps to Launch a Cloud SQL Instance 
Search → SQL → create instance  → basic information RAM, vCPU, 

# Environments for Teams
Production  —> live 
Dev → used by dev team
Test → used by testers 
UAT → used by User Acceptance Testers
Bizz → used by business team 


Dev → test → UAT → Biz → Production 

Docker → containerization → removed the env dependencies 


VM Instance, MIG, Networking, Storage Classes, IAM,  Databases. 

POC → Proof of Concepts 

CLI - CloudShell and Cloud SDK (you can use it when you are not logged in your gcp console).

Cloud SQL - mySQL, PostgreSQL, SQL server. 1000GB
These are all the relational DB, spanner is also relational.  → PB 


# Relational Databases 
Every table has the relation between each other 

Emp
Dept 

# Non Relational Databases 
There is no relation in the data. Eg -> big table, time series database. 
