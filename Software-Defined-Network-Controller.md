## 1. Mininet
### 1-1. 5G Core
[Bridge Mininet to the outside world](https://gns3.teachable.com/courses/24014/lectures/431876) - register required to read (June 2, 2023)  
[MiniNet host talking to Internet](https://techandtrains.com/2013/11/24/mininet-host-talking-to-internet/) - Python code example  
[Mininet topology and connect it to the internet via NAT](https://stackoverflow.com/a/56032045/5595995) - Python code sample  

### 1-2. Access Control Lists (ACL) Table
[Hierarchical Policy Management in SDN](https://www.cse.scu.edu/~m1wang/projects/SDN_hierarchicalPolicy_14f.pdf)  
[Access Control Lists (ACL) Explained by Cisco](https://community.cisco.com/t5/networking-knowledge-base/access-control-lists-acl-explained/ta-p/4182349)  

### 1-3. Switch Flow Table
[OpenFlow verion 1.3.0 Specification from ONOS](https://opennetworking.org/wp-content/uploads/2014/10/openflow-spec-v1.3.0.pdf)  
[OpenFlow flow table by Hewlett Packard Enterprise](https://techhub.hpe.com/eginfolib/networking/docs/switches/5940/5200-1028b_openflow_cg/content/491966856.htm)

## 2. Software Defined Network
[P4 Tutorial Welcome](https://lakis.web.elte.hu/prognets201920II/Labs/P4_tutorial.pdf) - visual explanation of control and data planes  
[Term by Microsoft](https://learn.microsoft.com/en-us/archive/blogs/tip_of_the_day/tip-of-the-day-demystifying-software-defined-networking-terms-the-cloud-compass-sdn-data-flows) 



Autoconf and Make
https://www.edwardrosten.com/code/autoconf/old.html

# Please, not forget "> configure"
$ autoconf configure.ac > configure
$ chmod +x configure
$ ./configure 

Client and Gateway Installation
    https://github.com/WaverleyLabs/fwknop/blob/master/Waverley%20Labs%20OpenSDP%20Installation%20and%20Configuration.pdf
    

MySQL

'Mysql' is the client program , while mysqld is the server instance--
    the 'd' in mysqld stands for daemon. 

Installation

	MySQL (mysql)

	(1) Download DEB [1]
	(2) Install
	(3) $ apt-get install update [2]
	(4) $ apt-get install mysql-server
	(5) $ apt-get install mysql-shell


Import database to MySQL -- questionable
	(1) Create a mysql User and Group
	(2) Data Directory Initialization 

MySQLD (mysqld)
    Looks like installed by $ apt-get install mysql-server
    You could check by $ systemctl status mysql
       You should see "Process: 7815 ExecStart=/usr/sbin/mysqld" line

Error
   Acces denined [6]
       You need to log into mysql and add new user with password
       after this you need to log in with the user ID like
       $ mysql -u <user ID>

Import database
    $ mysql -u <user ID>
    mysql> SHOW DATABASES;
        if your database not existed
    mysql> CREATE DATABASE <database name>;
    mysql> exit;
    $ mysql -u <user ID> -p <database name> < <SQL file> [7]


Software Defined Perimeter
    (1) Client
        Installation
            Followed https://raw.githubusercontent.com/WaverleyLabs/fwknop/master/Waverley%20Labs%20OpenSDP%20Installation%20and%20Configuration.pdf
            If error at the step 3, $ sudo apt --fix-broken install            
                 

[1]: https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/#apt-repo-setup
[2]: https://dev.mysql.com/doc/mysql-shell/8.0/en/mysql-shell-install-linux-quick.html
[3]: https://dev.mysql.com/doc/refman/8.0/en/binary-installation.html#binary-installation-createsysuser
[4]: https://dev.mysql.com/doc/refman/8.0/en/data-directory-initialization.html
[5]: https://phoenixnap.com/kb/how-to-reset-mysql-root-password-windows-linux
[6]: https://stackoverflow.com/a/42742610/5595995
[7]: https://stackoverflow.com/a/4546797/5595995





