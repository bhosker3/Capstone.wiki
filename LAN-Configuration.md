## Active Directory
### Windows Server 2019 Standard



## Workstation 1
### Windows 10

* Right-click the Ethernet icon in the taskbar tray and click **Open Network & Internet settings**
* Select **Ethernet** and click **Change adapter options**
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



## File Server 1
### Windows Server Core 2019



## File Server 2
### Windows Server Core 2019



## Ubuntu Workstation
### Ubuntu 20.04 LTS

