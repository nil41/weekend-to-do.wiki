yum -y install httpd > /var/log/installapache.out 2>&1
########################################################
what is appspec.yml file ?

     pattern: "**"
    
hooks:
   BeforeInstall:
    - location: scripts/installapache.sh
      runas: root
    
###############################################################
Google App Engine (GAE):-
-platform for devloping and hosting web applications in Google data centers.
-applications are sandboxes and run across multiple servers.
-it offers automatic scaling of web applications on additional demands.
-free upto certain level.

-compated with EC2
=================================
VPC:-
2 types
 1. auto mode:- creates 1 subnet in each region with specific ip ranges
 2. custom mode:- we need to create subnets munually

-once create then also we can switch from auto mode vpc nw to custom mode vpc nw
-each subnets have reserved ip address:- first 2 and last 2
-each nw bydefault creates route to internet
-if you have more than 7000 instances then you have to create additional nw

-vpc limit 5 per project
-communication between nw done by public ips
-100 subnets per project
-communication between subnet done by private ips
#######################################################
