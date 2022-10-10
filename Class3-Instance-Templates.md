Instance template 
MIG 

It is a resource that you can use to create the VMs. The same template is used in MIG 

MIG - managed instance group. 

When to use the instance template
When you want to create the VMs very quickly. When you want to create many servers in one go.

https://cloud.google.com/compute/docs/instance-templates?authuser=8&_ga=2.247296324.-1778385926.1635043090

Resources → compute engine, GKE, app engine, databases, 

Price → free of cost 

How to update instance template 
You can update the IT by just editing this template. 

How to create an instance template 
via GUI
Go to navigation menu → compute engine → instance template → create instance template (search → instance template )
via CLI
    

Difference between REDHAT and UBUNTU 

Apache installation in ubuntu 
apt-get install apache2 -y
apt install apache2

Apache installation in redhat
yum install httpd -y 

dnf install httpd

CLI for instance template creation 
gcloud compute instance-templates create example-template-with-startup \
    --image-family debian-9 \
    --image-project debian-cloud \
    --metadata startup-script='#! /bin/bash
    sudo apt install -y apache2
    scp myuser@108.59.87.185:index.php /var/www/'

CLI Command to create VM

gcloud compute instances create VM_NAME \
  --image-project=debian-cloud \
  --image-family=debian-10 \
  --metadata=startup-script='
MIG - managed instance Group 
