## Important Project Aspects
* Background of APT32 Attack
* Network Architecture and Configurations
* Malicious Tools
* Attack Process

### Background of APT32 Attack
The most important aspect of this project was to fully understand the lifecycle and actions APT32 took to compromise their victim's network. What has been most helpful in understanding this information was Cybereason's lifecycle [publication](https://www.cybereason.com/hubfs/Cybereason%20Labs%20Analysis%20Operation%20Cobalt%20Kitty-Part1.pdf) of what they had found when analyzing the attack. This was the foundation for our project. All details of the attack, are included in this publication, the main sections being: penetration phase, establishing a foothold, C2 Communication, internal reconnaissance, and lateral movement. Strong documentation and close analysis have helped us recognize the important features of the APT32 attack that we need to incorporate in our project. This portion of our project was part of our [Project 1](https://github.com/bhosker3/Capstone/wiki/APT-32-Attack-Life-cycle:-Operation-Cobalt-Kitty), details of which can be seen under our "Project 1" section on our wiki page. 

In this attack, APT32 relentlessly attempts to hold a presence in the network. Upon being caught, APT32 unleashes 80+ payloads and attacks in order to remain in the network, unfortunately, the Cybereason publication does not cover every single payload. Despite this, selecting Cybereason's lifecycle publication was the best choice because of their in depth analysis of the main points of the attack (mentioned above). We felt that other attack lifecycles did not provide as much detail as Cybereason's, and had we selected one of the other lifecycles, our project would not be as realistic as we had hoped. 