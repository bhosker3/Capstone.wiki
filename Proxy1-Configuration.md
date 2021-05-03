### CentOS 7
* Configure networking by typing the command 
```nmtui```

* Change the IPv4 address from ```automatic``` to ```manual``` and enter the following values:
```
IP Address: 10.0.4.2/24
Default Gateway: 10.0.4.1
Preferred DNS server: 10.0.4.1
```
* Update the Proxy Server
```
yum update -y
```
* Run the command below to enable the repository and install NGINX
```
yum install epel-release -y
```
* Install NGINX 
```
yum install NGINX -y
```
* Start, enable and open the firewall to allow NGINX to function properly
```
systemctl start nginx
systemctl enable nginx

firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-service=https
firewall-cmd --reload
```
* Edit the NGINX default config file to configure the proxy
```
nano /etc/nginx/nginx.conf
```
* Add the following lines above the ```server {``` section
```
upstream backend_servers {
    server 10.0.5.102;
    server 10.0.5.103;
}
```
* Edit the ```server {``` section to match the following
```
server {
    listen 80;
        server_name 10.0.4.2;
        location / {
        proxy_pass http://backend_servers;
    }
}
```
* Check to see if the NGINX configuration is acceptible
```
nginx -t
```
* If there are no errors, restart the NGINX service
```
systemctl restart nginx
```
* Browse to the IP of Proxy Server 1 to see if the proxy is successful
