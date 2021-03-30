
### CentOS 7
* Configure networking by typing the command 
```nmtui```

* Change the IPv4 address from ```automatic``` to ```manual``` and enter the following values:
```
IP Address: 10.0.5.105/24
Default Gateway: 10.0.5.1
Preferred DNS server: 10.0.5.10
```

* Update the Database Server
``` 
yum update -y
```

* Install MariaDB, start, and enable the service
```
yum install mariadb mariadb-server -y
systemctl start mariadb
systemctl enable mariadb
```

* Securely install MYSQL and answer the questions accordingly
```
mysql_secure_installation
```
* Log into the MariaDB database, create a database, and a remote user
```
# Hit enter when prompted for the root password
mysql -u root -p

mysql> create database 'bolt_cms';

mysql> create user 'bolt'@'localhost' identified by 'password';
mysql> create user 'bolt'@'10.0.5.103' identified by 'password';

mysql> grant all on 'bolt_cms'.* to 'bolt'@'localhost'
mysql> grant all on 'bolt_cms'.* to 'bolt'@'10.0.5.103'
mysql> flush privileges;

mysql> exit
```
* Open port ```3306``` on the database firewall
```
firewall-cmd --add-port=3306/tcp --permanent --zone=public
firewall-cmd --reload
```
