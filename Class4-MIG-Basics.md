
Load Balancing
Auto scaling → 
Scale in  → when instances are added 
Scale out → when instances are removed 


100 - servers 
Round robin technique 



Horizontal Scaling →  you add the additional nodes, compute engines 
Laptop1(i5, 1.8GHz, 8GB RAM), Laptop2(i5, 1.8GHz, 8GB RAM) 

Vertical Scaling → you add the power to your current machines. 

Laptop → i5, 1.8GHz, 8GB RAM
i5, 2.3 GHz, 32GB



Load Balancer → 

https://cloud.google.com/load-balancing/docs/load-balancing-overview


What is a load balancer used for?
Load balancers improve application availability and responsiveness and prevent server overload. Each load balancer sits between client devices and backend servers, receiving and then distributing incoming requests to any available server capable of fulfilling them.

z`
Load balancing algorithm techniques
Round Robin Algorithm. Round robin (RR) algorithm is a circular distribution of requests to enterprise servers in a sequence. ...
Least connections. ...
Weighted least connections. ...
Source IP hash. ...
URL hash. 
The least response time. ...
The least bandwidth method. ...
The custom load method.


Steps to create a load Balancer
Front end service
Backend service
Host path 

Prerequisites 
Instance template 
MIG 

https://cloud.google.com/compute/docs/autoscaler?authuser=8&_ga=2.121074248.-1778385926.1635043090#scale-in_controls


Types of Load Balancers 
HTTP(s) LB
TCP/PROXY
TCP/UDP 
SSL/PROXY

Global        Regional        Internal        External 

Load balancer                        Underlying technology
Global external HTTP(S) load balancer        GFEs, Envoy
Global external HTTP(S) load balancer (Classic)    GFEs
Regional external HTTP(S) load balancer        Envoy, Maglev
Internal HTTP(S) load balancer                Andromeda, Envoy
External TCP proxy load balancer            GFEs
External SSL proxy load balancer            GFEs
Internal regional TCP proxy load balancer    Andromeda, Envoy
External TCP/UDP network load balancer       Maglev
Internal TCP/UDP load balancer            Andromeda

Which load balancers to be chosen 
E Commerce - https 
Networking → tcp/proxy 
        tcp/udp 


upstream connect error or disconnect/reset before headers. retried and the latest reset reason: connection failure, transport failure reason: delayed connect error: 111
