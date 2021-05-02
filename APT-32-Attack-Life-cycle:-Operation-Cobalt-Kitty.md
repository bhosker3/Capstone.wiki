## Topic: APT Demonstration and Analysis
Understanding how cyber-criminals operate and successfully compromise networks is a major leap towards being able to stop them. Throughout our capstone project, we will be researching the processes APT (Advanced Persistent Threat) groups use to breach company cyber defenses; ultimately, we are working towards our own demonstration and documentation of the full attack process. Upon completion, our project will be able to teach others on the prevention of common techniques used by the most dangerous cyber-criminal organizations. 

### Overview
In the past year, I (Ben Hosker) was a victim of a financial cybercrime attack; the feeling of panic as my funds were taken from my bank account is something I will never forget. Dealing with the stress of attempting to fix the situation I found myself in was both stressful and frightening, this is something I wish nobody had to experience. After being affected by cybercrime, I am even more motivated to help prevent others from being affected in the future. To me, this felt like the world was ending, but I know that there are bigger attacks out there that can end organizations and can affect a person's career.  Looking at how cybercriminals execute their attacks helps us understand how to establish adequate security to prevent attacks in the future. Completing this project will greatly help us with our cybersecurity career; we will have an advantage over other students as we will enter the field with a strong understanding of what to expect from threats. 

### Description
The early stages of this project will be dedicated to researching different APTs and their effects on the cyber field. After studying the groups, we will begin the construction of our own closed environment, making it as close to a corporate network as possible, and begin the process of an attack. The ideal overall network will contain multiple firewalls, routers, and workstations segmented to be on their own individual networks. Each node will be configured with up-to-date security measures to help make the attack as realistic as possible. The configurations, attack process, and results will be demonstrated and documented so that others can understand the minds of criminals and the processes they are using to compromise organizations across the globe. 

### Abstract, Problem, and Purpose
* [[Abstract, Problem, and Purpose]]

### Background and History
* [[Background and History]]

### Concerns
* [[Concerns and Implications 1]]
* [[Concerns and Implications 2]]

# **Project 1**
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

# **Project 2**
Project 2 focused on the analysis of the victim network that was affected by APT32; the goals were to research the systems and servers that had been compromised during the attack. Upon completing the fundamental research, our next goal was to recreate the victim network in our own closed environment. 

#### Project 2 Objectives
* [Project 2 Board](https://github.com/bhosker3/Capstone/projects/4)

#### Project 2 Documentation
[Victim Network Research & Plan](https://github.com/bhosker3/Capstone/blob/master/Victim%20Nework%20Research%20%26%20Plan.pdf)   
[Victim Network Design](https://github.com/bhosker3/Capstone/blob/master/Victim%20Network%20Plan.JPG)   
[Detailed Closed Environment Plan](https://github.com/bhosker3/Capstone/blob/master/Detailed%20Closed%20Environment.JPG)

#### Project 2 Reflections
Project 2 was a success as well. Our goals were to research the victim network and begin planning the architecture for our closed environment. We researched the victim network through the Cybereason publication and came up with a plan for the architecture and OS for the individual systems and servers on our network (see Project 2 Documentation). In coordination with Prof. Devin Paden, we will have our virtual machines created and placed in a VMware vSphere environment that provides access to both of us. Despite the deadline of 11/20/20 for Project 2, the construction and configurations of our network will continue through the end of our Fall 2020 semester. 

#### Project 2 References
| | Citation |
| -- | -- | 
| [1](reference#5) | [Dahan, Assaf. Operation Cobalt Kitty: A Large-Scale APT in Asia Carried out by the OceanLotus Group](https://www.cybereason.com/blog/operation-cobalt-kitty-apt)
| | A detailed analysis of the Operation Cobalt Kitty lifecycle |


# **Project 3**
Project 3 will begin in the Spring 2020 Semester and will have 4 major goals associated with it. The starting goal will be the configuration of the entire controlled network; each of the 15 hosts will have to be placed in the correct network segment and configured to replicate an enterprise network. From here, we will be moving towards familiarizing ourselves with the tools of the attack. Once we have a strong understanding of the tools, we will move to the final goal of attacking the actual network. As we are attacking the network, we will be documenting the process for a final presentation of the project. 

#### Project 3 Objectives
  * [Project 3 Board](https://github.com/bhosker3/Capstone/projects/5)

#### Project 3 Sprints
  * [Sprint 1](https://github.com/bhosker3/Capstone/wiki/Project-3-Sprint-1)
  * [Sprint 2](https://github.com/bhosker3/Capstone/wiki/Project-3-Sprint-2)

#### Project 3 Dependencies
  [Network VMs](https://github.com/bhosker3/Capstone/blob/master/Detailed%20Closed%20Environment.JPG) 
  * Relies on VMware vSphere environment   

  [Network Addresses](https://github.com/bhosker3/Capstone/blob/master/Network%20Addresses.PNG)
  * IP addresses for all systems within the controlled environment

  [Network Configurations](https://github.com/bhosker3/Capstone/wiki/Network-Configurations)
  * Configurations for each node in the network

  [Malicious Tools](https://github.com/bhosker3/Capstone/blob/master/Project%20Dependencies.JPG)
  * Only open source tools will be used for this project
  * Some tools, such as Cobalt Strike, are too expensive and the same goals can be achieved using alternatives, such as Metasploit
#### Project 3 Reflections
  * [Ben Hosker](https://github.com/bhosker3/Capstone/wiki/Weekly-Implementation-Reflections-(Ben-Hosker))
  * [Josh Henderson](https://github.com/bhosker3/Capstone/wiki/Weekly-Implementation-Reflections-(Josh-Henderson))

#### Project 3 References
| | Citation |
| -- | -- | 
| [1](reference#5) | [Dahan, Assaf. Operation Cobalt Kitty: A Large-Scale APT in Asia Carried out by the OceanLotus Group](https://www.cybereason.com/blog/operation-cobalt-kitty-apt)
| | A detailed analysis of the Operation Cobalt Kitty lifecycle |


# **Project 4**
The main goal of Project 4 is to attack our victim network that we have spent the semester building. Now that the configuration stage is complete, all of our efforts will be put towards the attack, allowing us to pay close attention to all details relating to the attack. This project will begin with refreshing ourselves on the real APT32 attack to understand each step they took to successfully exfiltrate the data they were after. Once we understand each detail of the attack, we will be creating a plan of our own with minor changes to make this attack possible, as we are only students and not an APT. Once the plan is complete, the attack on the victim network will begin. Our attack will be fully documented to provide viewers an explanation of all the steps required to successfully execute an attack in this manner. In the future, this Wiki will contain a page dedicated to the attack.   

#### Project 4 Objectives
  * [Project 4 Board](https://github.com/bhosker3/Capstone/projects/7)

#### Project 4 Sprints
  * [Sprint 1](https://github.com/bhosker3/Capstone/wiki/Project-4-Sprint-1)
  * [Sprint 2](https://github.com/bhosker3/Capstone/wiki/Project-4-Sprint-2)

#### Project 4 Dependencies
  [Network VMs](https://github.com/bhosker3/Capstone/blob/master/Detailed%20Closed%20Environment.JPG) 
  * Relies on VMware vSphere environment

  [Network Configurations](https://github.com/bhosker3/Capstone/wiki/Network-Configurations)
  * Configurations for each node in the network

  [Malicious Tools](https://github.com/bhosker3/Capstone/blob/master/Project%20Dependencies.JPG)
  * Only open source tools will be used for this project
  * Some tools, such as Cobalt Strike, are too expensive and the same goals can be achieved using alternatives, such as Metasploit

  [Attack Process](https://github.com/bhosker3/Capstone/wiki/Attack-Process)
  * A generalized look at how we attack our own victim network based on how APT32 successfully compromised an organizations network

#### Project 4 Reflections
  * [Ben Hosker](https://github.com/bhosker3/Capstone/wiki/Weekly-Implementation-Reflections-(Ben-Hosker))
  * [Josh Henderson](https://github.com/bhosker3/Capstone/wiki/Weekly-Implementation-Reflections-(Josh-Henderson))

#### Project 4 References
| | Citation |
| -- | -- | 
| [1](reference#5) | [Dahan, Assaf. Operation Cobalt Kitty: A Large-Scale APT in Asia Carried out by the OceanLotus Group](https://www.cybereason.com/blog/operation-cobalt-kitty-apt)
| | A detailed analysis of the Operation Cobalt Kitty lifecycle |
