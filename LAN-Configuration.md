[Domain Controller](https://github.com/bhosker3/Capstone/wiki/Domain-Controller-Configuration)

[Workstation 1](https://github.com/bhosker3/Capstone/wiki/Workstation-1-Configuration)

[Workstation 2](https://github.com/bhosker3/Capstone/wiki/Workstation-2-Configuration)

## Domain Controller
### Windows Server 2019 Standard

#### Networking
* Right-click the Ethernet icon in the taskbar tray and click **Open Network & Internet settings**
* Select **Ethernet** and click **Change adapter options**
* Right-click the network adapter (Ethernet0) and select **Properties**
* Open the properties for **IPv4** and fill out the following static addresses:
```
IP address: 10.0.5.10
Subnet mask: 255.255.255.0
Default gateway: 10.0.5.1
Preferred DNS server: 127.0.0.1
```
* Open File Explorer, right-click **This PC**, and select **Properties**
* Click **Change settings** under **Computer name, domain, and workgroup settings**
* Click **Change** under the default **Computer Name** tab
* Rename the computer (AD-SRV19) and restart

#### Roles & Features Installation
* Open **Server Manager** if not already open, click **Manage** in the top right, and select **Add Roles and Features**
* Check the following **Server Roles**:
> * Active Directory Domain Services<br />
> * DHCP Server<br />
> * DNS Server<br />
> * File Server (under File and Storage Services > File and iSCSI Services)<br />
> * DFS Namespaces (under File and Storage Services > File and iSCSI Services)<br />
> * DFS Replication (under File and Storage Services > File and iSCSI Services)<br />
> * Storage Services (under File and Storage Services)
* Check the following **Features** under Remote Server Administration Tools > Role Administration Tools:
> * AD DS and AD LDS Tools
> * DHCP Server Tools
> * DNS Server Tools
> * File Services Tools
* Confirm and install the roles and features

#### Active Directory
* When prompted, promote the server to a domain controller
* Select **Add a new forest** and name the domain (capstone.local)
* Create and record the **Directory Services Restore Mode password**
* After the install, open **Active Directory Users and Computers**
* Navigate to the newly created domain and open the **Users** folder
* Create a new named user, right-click the new user, and select **Properties**
* Navigate to the **Member Of** tab and add the user to:
> * Administrators
> * Domain Admins
> * Domain Users

#### DHCP Configuration
* Under the notification flag in the top right, select **Complete DHCP configuration**
* Authorize the DHCP server in AD DS and commit
* Open the **DHCP manager**, right-click **IPv4**, and select **New Scope**
* Name the scope and define the range DHCP can utilize (10.0.5.100 - 10.0.5.200)
* Ensure the **Subnet mask** is set to 255.255.255.0
* Set the **Default gateway** to 10.0.5.1
* DNS Server should already be pointing to the Domain Controller, however make sure to add the address if it isn't already populated
* Select **Yes, I want to activate this scope now** and finish up the wizard

#### DNS Configuration
* Open the **DNS manager**, right-click **Forward Lookup Zones**, and select **New Zone**
* Select **Primary zone** and name the zone (capstone.local)
* Create a new file with the default file name and allow secure dynamic updates
* Right-click **Reverse Lookup Zones** and select **New Zone**
* Select **Primary zone**, **IPv4 Reverse Lookup Zone**, and set the **Network ID** to 10.0.5.
* Create a new file with the default file name and allow secure dynamic updates
* Add the following hosts to both the **Forward** and **Reverse Lookup Zones** once they've been configured and joined the domain:
> * File01 (10.0.5.7)
> * File02 (10.0.5.8)
> * Ubuntu-lan (10.0.5.5)
* Once DHCP is selected on the Windows 10 workstations, ping the Domain Controller (10.0.5.10)
* This should automatically add records to the **DNS manager**
* Ensure that all hosts have both forward and reverse pointers

#### Distributed File System
* Once the file servers (FILE01 & FILE02) have joined the domain, add the servers to the Server Manager:
> * Right-click **All Servers** and select **Add Servers**
> * Search for "FILE" in the search bar and add both FILE01 and FILE02
* Click **Manage** and **Add Roles and Features** again
* Select the "file01.capstone.local" server
* Check the following **Server Roles** under File and Storage Services:
> * File Server (under File and iSCSI Services)
> * DFS Replication (under File and iSCSI Services)
> * Storage Services
* Right-click on FILE01 in **All Servers** and select **Computer Management**
* Navigate to **Shared Folders**, right-click **Shares**, and select **New Share**
* Create folder path (C:\file01), give administrators full access and read-only access to all other users
* Follow the same steps to create a FILE02 share
* Open **DFS Management** on the Domain Controller
* Right-click **Namespaces** and select **New Namespace**
* Assign the Domain Controller as the namespace server (AD-SRV19)
* Name the namespace (fileshare) and click **Edit Settings**
* Select **All users have read and write permissions**
* Keep **Domain-based namespace** selected and finish up the wizard
* Right-click on the newly created namespace and select **New Folder**
* Name the folder (Capstone) and add the FILE01 and FILE02 folders as **Folder targets**
* Hit yes when prompted to create a replication group to sync the folder targets
* Add both FILE01 and FILE02 to the **DFS Replication Group** when prompted
* Set the **Primary member** to FILE01, select **Full mesh**, and finish up the wizard

## Workstation 1
### Windows 10

* Right-click the Ethernet icon in the taskbar tray and click **Open Network & Internet settings**
* Select **Ethernet** and click **Change adapter options**
* Right-click the network adapter (Ethernet0) and select **Properties**
* Open the properties for **IPv4** and fill out the following static addresses:
```
IP address: 10.0.5.100
Subnet mask: 255.255.255.0
Default gateway: 10.0.5.1
Preferred DNS server: 10.0.5.10
```
* Once Active Directory is set up, open File Explorer, right-click **This PC**, and select **Properties**
* Click **Change settings** under **Computer name, domain, and workgroup settings**
* Click **Change** under the default **Computer Name** tab
* Rename the computer (WIN10-1) and join the domain (capstone.local)
* Use a previously created domain admin account to join the domain and restart the VM
* Once DHCP is set up, navigate back to the **IPv4 Properties** and select **Obtain an IP address automatically**
* Open CMD and run the **ipconfig /all** command to ensure an IP address has been assigned

## Workstation 2
### Windows 10

* Right-click the Ethernet icon in the taskbar tray and click **Open Network & Internet settings**
* Select **Ethernet** and click **Change adapter options**
* Right-click the network adapter (Ethernet0) and select **Properties**
* Open the properties for **IPv4** and fill out the following static addresses:
```
IP address: 10.0.5.101
Subnet mask: 255.255.255.0
Default gateway: 10.0.5.1
Preferred DNS server: 10.0.5.10
```
* Once Active Directory is set up, open File Explorer, right-click **This PC**, and select **Properties**
* Click **Change settings** under **Computer name, domain, and workgroup settings**
* Click **Change** under the default **Computer Name** tab
* Rename the computer (WIN10-1) and join the domain (capstone.local)
* Use a previously created domain admin account to join the domain and restart the VM
* Once DHCP is set up, navigate back to the **IPv4 Properties** and select **Obtain an IP address automatically**
* Open CMD and run the **ipconfig /all** command to ensure an IP address has been assigned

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

