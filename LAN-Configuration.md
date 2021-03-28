[Domain Controller](https://github.com/bhosker3/Capstone/wiki/Domain-Controller-Configuration)

[Workstation 1](https://github.com/bhosker3/Capstone/wiki/Workstation-1-Configuration)

[Workstation 2](https://github.com/bhosker3/Capstone/wiki/Workstation-2-Configuration)

[File Server 1](https://github.com/bhosker3/Capstone/wiki/File-Server-1-Configuration)

[File Server 2](https://github.com/bhosker3/Capstone/wiki/File-Server-2-Configuration)

[Web Server 1](https://github.com/bhosker3/Capstone/wiki/Web-Server-1-Configuration)

## File Server 1
### Windows Server Core 2019

* Run the following command:
```sconfig```
* Set **Windows Update Settings** to **Manual**
* Fill out the following for **Network Settings**:
```
IP address: 10.0.5.7
Subnet mask: 255.255.255.0
Default gateway: 10.0.5.1
Preferred DNS server: 10.0.5.10
```
* Set the **Computer Name** to "FILE01", join the domain (capstone.local) using a domain admin account, and restart

## File Server 2
### Windows Server Core 2019

* Run the following command:
```sconfig```
* Set **Windows Update Settings** to **Manual**
* Fill out the following for **Network Settings**:
```
IP address: 10.0.5.8
Subnet mask: 255.255.255.0
Default gateway: 10.0.5.1
Preferred DNS server: 10.0.5.10
```
* Set the **Computer Name** to "FILE02", join the domain (capstone.local) using a domain admin account, and restart


## Web Server 1
### CentOS 7
* Configure networking by typing the command 
```nmtui```

* Change the IPv4 address from ```automatic``` to ```manual``` and enter the following values:
```
IP Address: 10.0.5.102/24
Default Gateway: 10.0.5.1
Preferred DNS server: 10.0.5.10
```
* From here, we will begin the installation and configuration of [Bolt CMS](https://boltcms.io/), an open-source blog site hosted on our CentOS 7 system

* Create a new ```non-root``` user with ```sudo``` access and log in using the account:
```
useradd bolt && passed bolt
usermod -aG wheel bolt
su - bolt
```

* Set the timezone 
```
sudo timedatectl list-timezones
sudo timedatectl set-timezone America/New_York
```

* Update the system
```
sudo yum update -y
```
* Install required packages for Bolt CMS
```
sudo yum install -y wget unzip bash-completion
```
* Disable SELinux
``` 
sudo setenforce 0 
```
* Install PHP 7.2 and other PHP extensions
```
sudo yum install -y php72w php72w-cli php72w-fpm php72w-mbstring php72w-zip php72w-mysql php72w-pgsql php72w-sqlite3 php72w-curl php72w-simplexml php72w-common php72w-gd php72w-intl php72w-json php72w-opcache php72w-xml php72w-zip php72w-common php72w-process
```
* Install NGINX
```
sudo yum install -y nginx
```
* Start and enable NGINX
```
sudo systemctl enable nginx.service
sudo systemctl start nginx.service
```
* Install MariaDB
```
sudo yum install -y MariaDB-server MariaDB-client
```
* Start and enable MariaDB
```
sudo systemctl enable mariadb.service
sudo systemctl start mariadb.service
```
* Install MySQL
```
sudo mysql_secure_installation
```
* ***Database will be stored remotely on Database 01/02 systems***
* Configure NGINX by editing ```bolt.conf```
```
sudo nano /etc/nginx/conf.d/bolt.conf
```
```
server {
  listen [::]:80;
  listen 80;

  server_name 10.0.5.102;

  index index.php index.html;
  root /var/www/bolt/public;

  location / {
    try_files $uri $uri/ /index.php?$query_string;
  }

  location ~ [^/]\.php(/|$) {
    try_files /index.php =404;
    fastcgi_split_path_info ^(.+?\.php)(/.*)$;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_param HTTP_PROXY "";
    fastcgi_param HTTPS $https if_not_empty;
    fastcgi_pass 127.0.0.1:9000;
    fastcgi_index index.php;
    include fastcgi_params;
  }
}
```
* Test the NGINX configuration
```
sudo nginx -t
```
* Reload NGINX
```
sudo systemctl reload nginx.service
```
* Create document root directory for Bolt CMS
```
sudo mkdir -p /var/www/bolt
```
* Change ownership of ```/var/www/bolt``` directory to ```bolt``` user
```
sudo chown -R bolt:bolt /var/www/bolt
```
* Navigate to document root
```
cd /var/www/bolt
```
* Download the latest release of Bolt CMS
```
wget https://bolt.cm/distribution/bolt-latest.zip
```
* Unzip Bolt CMS, remove the zip file, and move the Bolt CMS files and directories to /var/www/bolt
```
unzip bolt-latest.zip
rm bolt-latest.zip
mv bolt-v3.4.9/* bolt-v3.4.9/.* .  # Just press enter on warning
rmdir bolt-v3.4.9/
``` 
* Finish the installation by renaming the following files:
```
mv .bolt.yml.dist .bolt.yml
mv composer.json.dist composer.json
mv composer.lock.dist composer.lock
mv src/Site/CustomisationExtension.php.dist src/Site/CustomisationExtension.php 
```
* Change the ownership of the ```/var/www/bolt``` directory to ```nginx```
```
sudo chown -R nginx:nginx /var/www/bolt
```
* Edit the ```www.conf``` file to set the user and group to ```nginx```
```
sudo nano /etc/php-fpm.d/www.conf
# user = nginx
# group = nginx
```
* Restart ```php-fpm.service```
```
sudo systemctl restart php-fpm.service
```
* Change the supported database to ```mysql``` in the ```config.yml``` file
```
sudo nano /var/www/bolt/app/config/config.yml
```
```
database:
    driver: mysql
    username: bolt
    password: password
    databasename: bolt_cms
    host: 10.0.5.104
    port: 3306
```
* Open port ```3306``` on the firewall
```
sudo firewall-cmd --add-port=3306/tcp --permanent --zone=public
```
```
sudo systemctl restart firewall
```
* To complete the installation of Bolt CMS, use a web browser to access the web server IP address and follow the Bolt CMS installation wizard




## Ubuntu Workstation
### Ubuntu 20.04 LTS

