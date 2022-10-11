# Basics of Networking 

IP - internet protocol 
IPs are 2 types IPV4 and IPV6

IPV4 - 32 bit
1 bit means either 0 or 1 

4 octet → 1 octet consists of 8 bits. Each octet is separated by dot.

IP ranges start from 0 to 255. 
0.0.0.0
00000000.00000000.00000000.00000000

255.255.255.255 



111.100.2.11
01101111.01101100.00001100.00001011


# IPV4 has various Classes 
https://www.guru99.com/ip-address-Classes.html


Classes	Range					Network Address
Class A	0-127					xxx.
Eg - 10.3.1.0						10 → it is of Class A 

2 network part and host part 
Eg - 10 is network part, rest of the part is host part → 3.1.0 

Class B 	128-191				xxx.xxx
Class B has 2 network part and 2 host parts 

Class C 	192 - 223				xxx.xxx.xxx
It has 3 network part and 1 host part

Class D is reserved for multicasting 


Class E is not in use for us → these is reserved scientific purpose/defense 
Class D	224-255



# IP Header Classes:
Class
Address Range
Subnet masking
Example IP
Leading bits
Max number of networks
Application
IP Class A
1 to 126
255.0.0.0
1.1.1.1
8
128
Used for large number of hosts.
IP Class B
128 to 191
255.255.0.0
128.1.1.1
16
16384
Used for medium size network.
IP Class C
192 to 223
255.255.255.0
192.1.11.
24
2097157
Used for local area network.
IP Class D
224 to 239
NA
NA
NA
NA
Reserve for multi-tasking.
IP Class E
240 to 254
NA
NA
NA
NA
This Class is reserved for research and Development Purposes.



# VPC – Virtual private cloud 

Which of the following will have highest numbers IPs 
10.2.4.0/8
10.2.4.0/12
10.2.4.0/16
10.2.4.0/28

2^32 - 2^8 → 2^24
2^32 - 2^28 → 2^4

2^32 - 2^20 → 2^12 → in us central-1 

There are 4 IPs reserved for each allocation 
10.2.4.0/28 → 2^4 → 16 IPs we can allocate 

First and last IPs are reserved for networking masking 
2 IPs are reserved for internal use 

From 16iPs , you can only 12 IPs.


# Subnetting 

It is the process of dividing the network into subnetworks. 

124.12.45.0
……………1
……………2


How to create VPC 
Go to VPC network 
Create VPC



# Firewall Rules 


Allow-http
Allow-https
Allow-rdp
Allow-icmp
Allow-ssh 
Allow-internal 


Each firewall rules has its own priority 
Highest priority is 0 
Lowest is 65534
Default priority 1000

A single firewall having 2 rules , one is allowed and one denied and having the same priority so which one will be executed?

Reason → deny will supersede the allow firewall rule.


# MTU 
What is an MTU: MTU or Maximum Transmission unit, is the largest size packet that can be delivered in bytes without fragmentation. The largest size allowed over Ethernet and most of internet service providers is 1500 bytes. This means the maximum size a data packet can transmit is 1500 bytes.1

https://www.tp-link.com/us/support/faq/1134/

gcloud compute networks create new-vpc --project=river-direction-361616 --description=this\ vpc\ will\ be\ created\ for\ indian\ region\ --subnet-mode=custom --mtu=1460 --bgp-routing-mode=regional

$
gcloud compute networks subnets create NAME --project=river-direction-361616 --range=IP_RANGE --stack-type=IPV4_ONLY --network=new-vpc --region=REGION

$
gcloud compute networks subnets create mumbai-subnet --project=river-direction-361616 --description=this\ subnet\ for\ mumbai\ and\ delhi --range=10.0.0.0/28 --stack-type=IPV4_ONLY --network=new-vpc --region=asia-south1

$
gcloud compute networks subnets create delhi-subnet --project=river-direction-361616 --description=this\ subnet\ is\ for\ delhi --range=10.0.1.0/28 --stack-type=IPV4_ONLY --network=new-vpc --region=asia-south2

$
gcloud compute firewall-rules create new-vpc-allow-custom --project=river-direction-361616 --network=projects/river-direction-361616/global/networks/new-vpc --description=Allows\ connection\ from\ any\ source\ to\ any\ instance\ on\ the\ network\ using\ custom\ protocols. --direction=INGRESS --priority=65534 --source-ranges=,10.0.0.0/28,10.0.1.0/28 --action=ALLOW --rules=all

$
gcloud compute firewall-rules create new-vpc-allow-icmp --project=river-direction-361616 --network=projects/river-direction-361616/global/networks/new-vpc --description=Allows\ ICMP\ connections\ from\ any\ source\ to\ any\ instance\ on\ the\ network. --direction=INGRESS --priority=65534 --source-ranges=0.0.0.0/0 --action=ALLOW --rules=icmp

$
gcloud compute firewall-rules create new-vpc-allow-rdp --project=river-direction-361616 --network=projects/river-direction-361616/global/networks/new-vpc --description=Allows\ RDP\ connections\ from\ any\ source\ to\ any\ instance\ on\ the\ network\ using\ port\ 3389. --direction=INGRESS --priority=65534 --source-ranges=0.0.0.0/0 --action=ALLOW --rules=tcp:3389

$
gcloud compute firewall-rules create new-vpc-allow-ssh --project=river-direction-361616 --network=projects/river-direction-361616/global/networks/new-vpc --description=Allows\ TCP\ connections\ from\ any\ source\ to\ any\ instance\ on\ the\ network\ using\ port\ 22. --direction=INGRESS --priority=65534 --source-ranges=0.0.0.0/0 --action=ALLOW --rules=tcp:22
