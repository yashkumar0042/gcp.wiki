# Data Engineering →
Database → SQL 
Advanced SQL  → Group By, CTE (Common Table Expression), JOINS (left join, right, cross join, outer join)
Aggregate functions - min, max, count,

# Data Visualization → 
power BI, (how to get the data from various sources), MS, looker, apache beam, KAFKA, data fusion, dataflow, pubsub, HADOOP, 

Data WareHouse  → BigQuery 

#  Cloud Functions 
These allows you to trigger your code from google cloud, firebase, you can call cloud function directly from web, mobile app or via HTTP

Create a cloud function and we will deploy an app. 

#  GUI 
Cloud functions → create function → functionName→ location → save —> Run Time → python —> Deploy 

#  Dataflow Jobs 

2 types of jobs -> 
1 batch jobs  → all data in go 
2. Streaming job → continuous data and you are streaming the data. 

#  DataFlow templates 




#  PubSub  
Publish and Subscribe 
This service is used to send messages. Emails 

Subscription 
Topic 

https://cloud.google.com/dataflow/docs/tutorials/dataflow-stream-to-bigquery#gcloud



Case1  → we will stream the data from pubsub to bigquery 

Create pubsub topic
Create BQ dataset and table
Create dataflow template , it will take reference pubSub topic
We will create the function to push the data into bigquery 

Verify the data into BigQuery 

When you do the stuff from GUI, enable all the required APIS, if you are CLI then just run one command. → 
gcloud auth application-default login 
Create storage bucket 
gsutil mb gs://pub_sub
Create the pub sub topic 
gcloud pubsub topics create topic1
Create the pubsub subscription 
gcloud pubsub subscriptions create - - topic topic1 sub1

Create the scheduler jobs 


95  gcloud app deploy
   96  gcloud config set project evident-syntax-365216
   97  gcloud auth application-default login
   98  gsutil mb gs://pub_sub
   99  gsutil mb gs://pub_data
  100  gsutil mb gs://pub_data5878
  101  gcloud pubsub topic create topic1
  102  gcloud pubsub topics create topic1
  103  gcloud pubsub subscriptions create –topic topic1 sub1
  104  gcloud pubsub subscriptions create --topic topic1 sub1
  105  gcloud init
  106  gcloud scheduler jobs create pubsub positive-ratings-publisher   --schedule="* * * * *"   --location=us-central1-a   --topic="topic1"   --message-body='{"url": "https://beam.apache.org/", "review": "positive"}'
  107  gcloud auth application-default login
  108  gcloud scheduler jobs create pubsub positive-ratings-publisher   --schedule="* * * * *"   --location=us-central1-a   --topic="topic1"   --message-body='{"url": "https://beam.apache.org/", "review": "positive"}'
  109  id
  110  gcloud scheduler jobs create pubsub positive-ratings-publisher   --schedule="* * * * *"   --location=us-central1-a   --topic="topic1"   --message-body='{"url": "https://beam.apache.org/", "review": "positive"}'
  111  bq --location=us-central1-a mk PROJECT_ID:tutorial_dataset
  112  export PROJECT_ID=evident-syntax-365216
  113  bq --location=us-central1-a mk $PROJECT_ID:tutorial_dataset
  114  bq --location=us-central1-a mk PROJECT_ID:tutorial_dataset
  115  bq --location=us-central1-a mk evident-syntax-365216:tutorial_dataset
  116  bq --location=us-central1 mk evident-syntax-365216:tutorial_dataset
  117  bq mk     --table     evident-syntax-365216:tutorial_dataset.tutorial     url:STRING,review:STRING
  118  gcloud dataflow jobs run df1     --gcs-location gs://dataflow-templates/latest/PubSub_to_BigQuery     --region us-central1     --staging-location gs://pub_data5878/temp     --parameters inputTopic=projects/evident-syntax-365216/topics/topic1,outputTableSpec=evident-syntax-365216:tutorial_dataset.tutorial
  119  gcloud pubsub topics publish topic1   --message='{"url": "https://beam.apache.org/documentation/sdks/java/", "review": "positive"}'
  120  history




centos5878@cloudshell:~ (evident-syntax-365216)$ bq query --use_legacy_sql=false 'SELECT * FROM `'"evident-syntax-365216.tutorial_dataset.tutorial"'`'
centos5878@cloudshell:~ (evident-syntax-365216)$ bq query --use_legacy_sql=false 'SELECT * FROM `'"evident-syntax-365216.tutorial_dataset.tutorial"'`'
centos5878@cloudshell:~ (evident-syntax-365216)$ bq query --use_legacy_sql=false 'SELECT * FROM `'"evident-syntax-365216.tutorial_dataset.tutorial"'`'
centos5878@cloudshell:~ (evident-syntax-365216)$ bq query --use_legacy_sql=false 'SELECT * FROM `'"evident-syntax-365216.tutorial_dataset.tutorial"'`'
+--------------------------+----------+
|           url            |  review  |
+--------------------------+----------+
| https://beam.apache.org/ | negative |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | negative |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | negative |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | negative |
| https://beam.apache.org/ | negative |
| https://beam.apache.org/ | negative |
| https://beam.apache.org/ | positive |
| https://beam.apache.org/ | positive |
+--------------------------+----------+
