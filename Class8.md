### Gcloud cheatsheet - https://cloud.google.com/sdk/docs/cheatsheet

# VPC →virtual private cloud 

Creating your VMs in your default vpc (provided gcp). you can create your own. 
Advantages 
You dont need to reply on default vpc. 
It is more secure, by creating your own VPC
You can define/create your own custom IP ranges.
You can define your own firewalls , although you can import existing firewalls as well. 


# Firewall Rules 

Firewall Rules 
Allow-http
Allow-https
Allow-rdp
Allow-icmp
Allow-ssh 
Allow-internal 

allow /deny → 


Create 2 VMs in different same zones 
Try to deny firewall between 2 VMs  -> allow-icmp → delete and check the connection
Again allow/create the firewall and test the connection. 

# VPC Peering → 

The way to connect to VPCs. 


Peering → internal peering → within the project you require the peering
External peering → outside the project. 


Steps -1. Create 2 VPCs - mumbai vpc , delhi vpc 
Step2 . launch 1 instance in each 
Step3 - try to connect these 2 instances. 
Step4- you will not be able to connect, timeout error. 

Step5- create vpc peering - internal vpc peering.
1.	Delhi-mumbai
2. 	Mumbai-delhi  

Step1. Create connection 
step2 . mention vpc name 
Step3. Mention source vpc and destination vpc 
Step4. Create 

Same step to be followed vice-versa.


# Routes 
path/points of your network travel. How does your data travel ?

