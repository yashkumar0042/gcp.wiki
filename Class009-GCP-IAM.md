# IAM - Identity and Access Management 

# Identity ->
 it is used to manage the users and their roles?. It is the user’/accounts s unique ID. 

Email account - xyz@gmail.com
Group account → combo of various gmail IDs. 
Service accounts → combination of various organizational accounts, hcl.com
dev-fare-kube-project@gserviceaccount.hcl.com
Individual user → provide me the database access 
What is your service account → provide the access to service rather than individual. 


# Roles
Set of permission that allows you to perform specific tasks on GCP resource, database, network, app engine.

3 types of Roles 
Basic Roles → Owner → Editor → Viewer → Browser 
PreDefined  → provides you granular access for specific services. 
Custom Roles → when you want to create your own roles. 
New_role → compute admin (viewer), storage(viewer) 



# Command Lines 

  186  gcloud iam roles describe roles/spanner.dataadmin
  187  gcloud iam roles describe roles/compute.admin
  188  gcloud iam roles describe roles/compute.admin|wc -l
  189  gcloud iam roles describe roles/compute.admin|less
  190  gcloud iam roles describe roles/compute.admin|grep delete
  191  gcloud iam roles describe roles/storage.admin
  192  gcloud iam roles describe roles/spanner.admin
  193  gcloud iam roles describe roles/spanner.admin|grep dataadmin
  194  history
  195  gcloud iam roles describe roles/spanner.databaseadmin
  196  gcloud iam roles describe roles/spanner.databaseAdmin
