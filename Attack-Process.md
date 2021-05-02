## Generalized Attack Process 

### Penetration
1. Spear-Phishing attack sent to GMail of the user on WKS1 and WKS2
2. WKS user opens the malicious link that redirects to the spoofed "Google" server
3. Contains a Putty file that automatically runs when clicked-on 

### Foothold
1. Malicious link creates a Putty connection between attacker and victim
2. The attacker then takes control of the WKS systems 

### Persistence
1. Through the original access, the attacker implements a permanent access point on the victim system (DLL Hijacking)
2. Netcat is downloaded from Github onto the victim workstation

### Internal network scanning
1. Attackers scanned for open ports, services, OS fingerprints, and common vulnerabilities
2. Attackers also attempt to escalate privileges on the systems they have access to

### Lateral Movement
1. Attacker uses Mimikatz to obtain credentials on different systems (WKS, AD)
    * Stolen admin credentials allows for more installations of Mimikatz on other victim systems
2. Pass-the-hash was then used to move further around the network
3. Attacker locates system with desired "information"
4. Attacker extracts files and stores them on their own system
