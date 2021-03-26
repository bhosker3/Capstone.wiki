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