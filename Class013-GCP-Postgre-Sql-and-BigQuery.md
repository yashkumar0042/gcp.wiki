# PostGre SQL and MySQL Difference

MYSQL								PostGre SQL

Most popular DB					1. Advanced DB
C/C++							2. C
GUI of mySQL - Workbench				3. GUI - pgadmin
Does not support partial bitmap and 			4. Supports all
Expression index
It is very simple to store the db and structure		5. Structure is complex.


# Installation of postGre sql 

CLI - gcloud services enable sqladmin.googleapis.com
GUI - search → sql → create instance → postgre sql → fill the required details → create instance 


# Steps to connect to Postgre sql instance via cloud shell 
Open cloud shell 
Enable the API → gcloud services enable sqladmin.googleapis.com
Connect to instance → gcloud sql connect instance_id –user postgres
		

# Database creation commands 
create database postdb
CREATE TABLE entries (guestName VARCHAR(255), content VARCHAR(255),
                    	entryID SERIAL PRIMARY KEY);

INSERT INTO entries (guestName, content) values ('first guest', 'I got here!');
INSERT INTO entries (guestName, content) values ('second guest', 'Me too!');



MySQL and Postgres → can handle upto TBs of data easily. 
Spanner → PBs of data. Handles real time transaction data. 
Bi


# BigQuery → 
it can handle PBs. fully managed , cost-effect and petabyte scale data warehouse where you run analytics and vast amounts of data. 


It is more on the data warehouse. 

# Hierarchy of BQ 
Project - icm-dev
Datasets - new_dataset
Tables - dev_data

Select * from dev_data

Select * from new_dataset.dev_data # it will work if you run it in single project.

If you have multiple project, then below query should be executed
Select * from icm-dev.new_dataset.dev_data

Select * from project_ID.datasetName.tableName;

# Environments of BQ
[BigQuery's sandbox](https://cloud.google.com/bigquery/docs/sandbox): Get started in the BigQuery sandbox, risk-free and at no cost. 
https://cloud.google.com/bigquery/docs/sandbox
[Google Cloud console quickstart](https://cloud.google.com/bigquery/docs/quickstarts/quickstart-web-ui): Familiarize yourself with the power of the BigQuery Console.
[Public datasets](https://cloud.google.com/bigquery/public-data): Experience BigQuery's performance by exploring large, real-world data from the Public Datasets Program.