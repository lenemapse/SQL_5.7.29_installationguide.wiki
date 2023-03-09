_**As part of the prerequisites of the Cloudera Distribution Hadoop project is necessary to install MySQL version 5.7.29. and setup High Availabily (HA) on the databases servers.**_

**The below document describes step by step how to install MySQL 5.7.29 on a RHEL 7.6 server**

### General Steps:

1. Installation of MySQL in the Edge Nodes.
2. Modify and setup the parameters in the database (update my.cnf file).
3. Configuring High Availability (HA) on the seconday node. 
4. Creation of the master users.
5. Run (slave) in the secondary node.
6. Creation of the Databases and users for Cloudera.
7. Validation of the databases and users created.

## Installation of MySQL in the Edge Nodes.

**Prerequisities:**

- [x] The installation requires a user with root permissions.
- [x] Set up the proxy environment variables before install.

1. Create a folder to store the mysql rpm packages.

Execute the below comand to create the folder

`mkdir /home/user/mysql` 

Add 777 permisions to the folder created

`chmod 777 /home/user/mysql` 

2. Download the rpm packages (mysql-5.7.29-1.el7.x86_64.rpm-bundle.tar)

`wget https://dev.mysql.com/get/Downloads/MySQL-5.7/mysql-5.7.29-1.el7.x86_64.rpm-bundle.tar` 


