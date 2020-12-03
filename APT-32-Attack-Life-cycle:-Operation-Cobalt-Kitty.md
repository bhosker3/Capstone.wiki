## Topic: APT Demonstration and Analysis
Understanding how cyber-criminals operate and successfully compromise networks is a major leap towards being able to stop them. Throughout our capstone project, we will be researching the processes APT (Advanced Persistent Threat) groups use to breach company cyber defenses; ultimately, we are working towards our own demonstration and documentation of the full attack process. Upon completion, our project will be able to teach others on the prevention of common techniques used by the most dangerous cyber-criminal organizations. 

### Overview
In the past year, I (Ben Hosker) was a victim of a financial cybercrime attack; the feeling of panic as my funds were taken from my bank account is something I will never forget. Dealing with the stress of attempting to fix the situation I found myself in was both stressful and frightening, this is something I wish nobody had to experience. After being affected by cybercrime, I am even more motivated to help prevent others from being affected in the future. To me, this felt like the world was ending, but I know that there are bigger attacks out there that can end organizations and can affect a person's career.  Looking at how cybercriminals execute their attacks helps us understand how to establish adequate security to prevent attacks in the future. Completing this project will greatly help us with our cybersecurity career; we will have an advantage over other students as we will enter the field with a strong understanding of what to expect from threats. 

### Description
The early stages of this project will be dedicated to researching different APTs and their effects on the cyber field. After studying the groups, I will begin the construction of my own closed environment, making it as close to a corporate network as possible, and begin the process of an attack. The ideal overall network will contain multiple firewalls, routers, and workstations segmented to be on their own individual networks. Each node will be configured with up-to-date security measures to help make the attack as realistic as possible. The configurations, attack process, and results will be demonstrated and documented so that others can understand the minds of criminals and the processes they are using to compromise organizations across the globe. 

### Abstract
Advanced Persistent Threat groups pose a major threat to organizations around the globe. Having the ability to understand and follow the malicious steps these attackers take will help show organizations how to secure their own networks in a more advanced manner. This project is an analysis of Cybereason's publication of APT32's _Operation Cobalt Kitty_ attack lifecycle which will lead to a full recreation of the attack in a controlled environment, with the goal being to learn how malicious actors can successfully penetrate a corporate network. 

### Problem
Keeping APTs out of networks is not an easy task, especially when it's virtually impossible to eliminate their online presence. Through the years, FireEye has studied and collected information on 30+ advanced threat groups from all over the world. Some groups have had the intention of causing physical damage to their adversary's network, while others seek valuable private information held on an organization's servers. These groups create and carry out multiple attacks, usually using different methods of attack and utilizing previous attacks to further or begin another. Often times, APTs are government-funded and will stop at nothing to achieve their goals, making them even more dangerous than lower-level attackers. Corporations and even governments are becoming exponentially vulnerable in recent years due to the complexity of systems and the subsequent methods of attack, and the growing collective knowledge base of these APT groups.

### Purpose
Companies such as FireEye study APT activity to discover the methods used to carry out attacks and how these malicious actors achieve their goals. This information is extremely valuable for the victim company and companies that wish to enhance their security. As members of the cybersecurity community, we understand the importance of publications that document the full attack lifecycle of an APT; however, there is a major difference in the level of learning between reading a publication and recreating the findings on our own. The purpose of this capstone project is to challenge ourselves with recreating an attack, specifically APT32's, to better understand exactly how an attacker can enter, move around, and extract private information for a company's network. This will not only help us understand attacks on a higher level, but will better prepare us for a future in the field of cybersecurity. 

### Concerns
* [[Concerns and Implications 1]]
* [[Concerns and Implications 2]]

## **Project 1**
Project 1 focused on the overall research of the APT32 Operation Cobalt Kitty Attack Lifecycle; the goal was to understand the timeline, plan, and tools used by APT32 to complete their mission.

#### Project 1 Objectives
[Project 1 Board](https://github.com/bhosker3/Capstone/projects/1)

#### Project 1 Documentation
[Attack Lifecycle Research](https://github.com/bhosker3/Capstone/blob/master/APT%2032%20-%20Operation%20Cobalt%20Kitty.pdf)   
[Malware Research](https://github.com/bhosker3/Capstone/blob/master/Malware%20-%20Operation%20Cobalt%20Kitty%20.pdf)

#### Project 1 Reflections
This portion of our Capstone project was about gathering the essential information needed to understand all aspects of the attack. Everything from APT32's background to each step taken by them needed to be documented and analyzed to allow us to move forward to Project 2. Our "Attack Lifecycle Research" (above) is where we gathered our thoughts and collected what we thought was essential for us to understand. Our research is based on the publication by Cybereason, who analyzed Operation Cobalt Kitty; this is our reference for when we need to pull specific information for this project. Project 1 was a success in our opinion, our main goals were to research the attack as a whole, research the malware used, and research the victim network. We decided to move the victim network research to Project 2, giving us more time to take a more detailed look at the network and come up with a plan. See Project 2 (below) for more information on the victim network research.


#### Project 1 References
| | Citation |
| -- | -- | 
| [1](references#1) | [“Anatomy of an APT Attack: Step by Step Approach.” Infosec Resources, 12 Sept. 2018](https://resources.infosecinstitute.com/anatomy-of-an-apt-attack-step-by-step-approach/).
|  | This source breaks down a typical lifecycle for an attack |
| [2](references#2) | [APT32, SeaLotus, OceanLotus, APT-C-00, Group G0050 MITRE ATT&CK®](https://attack.mitre.org/groups/G0050/).
|  | This is a breakdown of APT32 techniques being used to attack networks |
| [3](references#3) | [Carr, Nick. Cyber Espionage Is Alive and Well: APT32 and the Threat to Global Corporations. May 2017](https://www.fireeye.com/blog/threat-research/2017/05/cyber-espionage-apt32.html)
|  | Here, FireEye explains the background information of APT32 | 
| [4](reference#5) | [Dahan, Assaf. Operation Cobalt Kitty: A Large-Scale APT in Asia Carried out by the OceanLotus Group](https://www.cybereason.com/blog/operation-cobalt-kitty-apt)
| | A detailed analysis of the Operation Cobalt Kitty lifecycle |


## **Project 2**
Project 2 focused on the analysis of the victim network that was affected by APT32; the goals were to research the systems and servers that had been compromised during the attack. Upon completing the fundamental research, our next goal was to recreate the victim network in our own closed environment. 

#### Project 2 Objectives
* [Project 2 Board](https://github.com/bhosker3/Capstone/projects/4)

#### Project 2 Documentation
[Victim Network Research & Plan](https://github.com/bhosker3/Capstone/blob/master/Victim%20Nework%20Research%20%26%20Plan.pdf)   
[Victim Network Design](https://github.com/bhosker3/Capstone/blob/master/Victim%20Network%20Plan.JPG)   
[Detailed Closed Environment Plan](https://github.com/bhosker3/Capstone/blob/master/Detailed%20Closed%20Environment.JPG)

#### Project 1 Reflections
Project 2 was a success as well. Our goals were to research the victim network and begin planning the architecture for our closed environment. We researched the victim network through the Cybereason publication and came up with a plan for the architecture and OS for the individual systems and servers on our network (see Project 2 Documentation). In coordination with Prof. Devin Paden, we will have our virtual machines created and placed in a VMware vSphere environment that provides access to both of us. Despite the deadline of 11/20/20 for Project 2, the construction and configurations of our network will continue through the end of our Fall 2020 semester. 

#### Project 2 References
| | Citation |
| -- | -- | 
| [1](reference#5) | [Dahan, Assaf. Operation Cobalt Kitty: A Large-Scale APT in Asia Carried out by the OceanLotus Group](https://www.cybereason.com/blog/operation-cobalt-kitty-apt)
| | A detailed analysis of the Operation Cobalt Kitty lifecycle |


