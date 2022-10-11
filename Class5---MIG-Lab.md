Apache startup Script in GCP 
#! /bin/bash
apt update
apt -y install apache2
echo "welcome from server $`hostname -i`"  >/var/www/html/index.html

To know the status of apache server
sudo systemctl status apache2

To restart the apache server
sudo systemctl restart apache2


> → create the new file or overwrite the existing file
>> → append the existing file

Instance Groups → when you want to launch the server in the group. 
Managed Instance Group (stateless) → when we dont care about the state of the launch instance → VMs
Managed Instance Group (Stateful) → DBs and legacy apps
Unmanaged Instance Group → when you want to launch diff types of VMs then you use this group. You need to manage those VMs Manually. 


MIG → 
Create the VMs by the help of templates 
Health check → 60% over cpu utilization 
