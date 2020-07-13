create the AWS account 
create the EC2 instance 

after creating the local ssh and placing the xxxx.pem file: 

connect using ssh via : 
 
     cd ssh
     ssh -i "NutrAssistant.pem" ubuntu@ec2-18-157-184-215.eu-central-1.compute.amazonaws.com

to run django app server : 

     cd NutrAssistant
     cd NA_Project
     sudo python3 manage.py runserver 0.0.0.0:80

to open psl shell:

     sudo su postgres

     command will prompt: 
     postgres=#

to list the dbs using \l command:

     postgres=# \l
     see the list end type q to exit 

to connect to a db: 

     postgres=#  \c NutrAssistant_DB
 
 
to list tables: 

      postgres=# \dt

select from a table: 

      SELECT * FROM public."NA_WebApp_recipe";
