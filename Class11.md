# Cloud Storage → 

Service which is used for storing the objects. An object is a data and can be in any file format. (txt, json, csv, audio, video)

Structured data→ txt, csv, json
Unstructured data → image, audio, video. 

Objects are stored in a container , this container is called a bucket. 



# Google Cloud Storage Hierarchy 

Organization → ikea.com
Project → dev-project
Bucket → testing
Object → test.data 

# Tools for Cloud Storage 
Console → 
Google Cloud CLI → cloud shell and cloud sdk 
Client Libraries 
To create a bucket by python code 
Package - google.cloud, 
from google.cloud import storage 

def createBucket(bucket_name):
	Bucket_name
	Bucket_Class
	Location

Return createBucket()

C++, C#, Java, NodeJS, Python, Go, Ruby, PHP

Rest API → you can manage your storage data using json and xml. 

Securing the Cloud Storage Data 
IAM
Data Encryption 
Authentication 
Bucket Lock
Object Versioning 

# How to create the storage Bucket 
CLi → gcloud and gsutil 
gcloud storage buckets create gs://sample_data

gcloud storage buckets create gs://my_12ka4_bucket
gcloud storage rm --recursive gs://my_12ka4_bucket

gsutil mb gs://sample_data 
gsutil mb gs://brandnew_bucket
gsutil rm -r gs://brandnew_bucket

# How to delete a project 
Navigation Bar → IAM and Admin → Manage Resources 


GUI → Graphical User Interface
Search → buckets 
NavigationBar → CLoud Storage → buckets 
Create 
Bucket Name 

# Naming Guidelines  for Bucket Name
https://cloud.google.com/storage/docs/naming-buckets?authuser=8&_ga=2.218116569.-1778385926.1635043090

Your bucket names must meet the following requirements:
Bucket names can only contain lowercase letters, numeric characters, dashes (-), underscores (_), and dots (.). Spaces are not allowed. Names containing dots require[ verification](https://cloud.google.com/storage/docs/domain-name-verification?authuser=8).
Bucket names must start and end with a number or letter.
Bucket names must contain 3-63 characters. Names containing dots can contain up to 222 characters, but each dot-separated component can be no longer than 63 characters.
Bucket names cannot be represented as an IP address in dotted-decimal notation (for example, 192.168.5.4).
Bucket names cannot begin with the "goog" prefix.
Bucket names cannot contain "google" or close misspellings, such as "g00gle".
Where to Store Your Data 
Multiple Region
Dual Region
Region


# Storage Classes 
Standard → frequently access data, eg - real time data of DB
NearLine → 30 days , backups monthly. 
ColdLine → data is accessible quarterly 
Archive → once in a year 
https://cloud.google.com/storage/docs/storage-classes?authuser=8&_ga=2.224751962.-1778385926.1635043090

standard
nearline
coldline
archive

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-da23aa48-7fff-c9c7-f82f-8b02c95b02d2"><div dir="ltr" style="margin-left:0pt;" align="left">

  | standard | nearline | coldline | archive
-- | -- | -- | -- | --
Availability | 99.99% 99.99% - region | 99.95%99.9 | 99.95%99.9 | 99.9599.9
Cost | Per month$0.026 Data RetrievalFree | Per month$0.010Data Retrieval$0.010 | Per month$0.007 Data Retrieval$0.015 | Per month$0.0024 Data Retrieval$0.02

</div></b><!--EndFragment-->
</body>
</html>


Std - 99.999999
ColdlInes - 99.9

Durability → 11 9S, 99.999999999%