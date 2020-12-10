## Important Project Aspects
* Background of APT32 Attack
* Network Architecture and Configurations
* Malicious Tools
* Attack Process


### Background of APT32 Attack
The most important aspect of this project was to fully understand the lifecycle and actions APT32 took to compromise their victim's network. What has been most helpful in understanding this information was Cybereason's lifecycle [publication](https://www.cybereason.com/hubfs/Cybereason%20Labs%20Analysis%20Operation%20Cobalt%20Kitty-Part1.pdf) of what they had found when analyzing the attack. This was the foundation for our project. All details of the attack, are included in this publication, the main sections being: penetration phase, establishing a foothold, C2 Communication, internal reconnaissance, and lateral movement. Strong documentation and close analysis have helped us recognize the important features of the APT32 attack that we need to incorporate in our project. This portion of our project was part of our [Project 1](https://github.com/bhosker3/Capstone/wiki/APT-32-Attack-Life-cycle:-Operation-Cobalt-Kitty), details of which can be seen under our "Project 1" section on our wiki page. 

In this attack, APT32 relentlessly attempts to hold a presence in the network. Upon being caught, APT32 unleashed 80+ payloads and attacks in order to remain in the network; unfortunately, the Cybereason publication does not cover every single payload. Despite this, selecting Cybereason's lifecycle publication was the best choice because of their in-depth analysis of the main points of the attack (mentioned above). We felt that other attack lifecycles did not provide as much detail as Cybereason's, and had we selected one of the other lifecycles, our project would not be as realistic as we had hoped. 

### Network Architecture and Configurations
Cybereason's publication of the attack lifecycle helped us understand the network architecture of the victim network as well, another important piece to this project. Initially, we were overwhelmed thinking about how we would design our own network to mirror the attack. We understood certain things that had to be present, such as an Active Directory server and victim workstations, but we did not understand how complex to make it. However, following the lifecycle shed light on a portion of how the victim network was structured (systems involved in the attack). From this, we began piecing together a similar network of our own. We came to the conclusion that our network will consist of 15 systems, our network architecture can be seen [here](https://github.com/bhosker3/Capstone/blob/master/Victim%20Network%20Plan.JPG). The network architecture and configurations portion of our project fell under our Project 2 tasks, more details on this project can be found [here](https://github.com/bhosker3/Capstone/wiki/APT-32-Attack-Life-cycle%3A-Operation-Cobalt-Kitty) under "Project 2".

Configurations for these systems will be less daunting than the initial design planning. Our classes have given us the opportunity to work with countless systems, using both Windows and Linux. Through our Computer Networking & Cybersecurity major experience at Champlain College, we are efficient in configuring full networks from the ground up. Relying on our own documentation and documentation found online, configuring a network of 15 systems will be tedious but less than challenging. Our systems will include the following operating systems, all of which we have worked with before: VyOS, Ubuntu 20.04, CentOS 7, Kali Linux, Windows Server 2019, Windows Server Core 2019, and Windows 10. A more detailed chart containing hosts, operating systems, and purposes can be found [here](https://github.com/bhosker3/Capstone/blob/master/Detailed%20Closed%20Environment.JPG). 

We would like to thank Professor Devin Paden ( [gmcyber](https://github.com/gmcyber) ) for providing us with our VMs for this project.

### Malicious Tools

### Attack Process

### Conclusion
Publishing attack lifecycles is important because it gives us a detailed look at what to expect from a sophisticated group of attackers. Knowing what to expect can help a company better prepare for an attack on its network. As seen, Cybereason takes its publications seriously and tries to provide an abundance of detail on how the APT was successful. Cybereason is not alone in this endeavor, top cybersecurity companies including FireEye, CrowdStrike, and Symantec, have all published detailed attack lifecycles to help companies understand the level of talent they may face. We hope that by going through Cybereason's APT32 attack lifecycle, we will learn how to protect any networks we work with upon entering the field of cybersecurity. 

