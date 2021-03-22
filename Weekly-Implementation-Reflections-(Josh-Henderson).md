## Week 2
This week was fairly light for Capstone, consisting of just assigning and setting addresses for our currently available VMs. Ben and I worked together on these tasks since they were decently simple and quick.

Looking forward to next week, we're hoping to retrieve the rest of the VMs that we'll need and get started on setting addresses as well. Once that's all set, we'll move into making the servers redundant as well as setting up any services we'll need on each VM.

## Week 3 & 4
For these past weeks, we finished up our currently available VMs and setting up the services associated with the corresponding servers (i.e. DNS). We created a spreadsheet containing the assigned addresses of the VMs we will be using, and will be using that going forward as a reference for the rest of our VMs.

For next week, we'll start exploring payloads and the tools we will be using to exploit the victim network. We're thinking about looking through Metasploit to see if any of the exploits overlap with those we've done research on, and we may even look into creating payloads using information gathered from Ali's SEC-440 course where we are studying offensive security and reverse engineering.

## Week 5

This week we began exploring the tools we'll use for the attack cycle that will take place in the next sprint. We focused heavily on Metasploit, since it boasts a huge collection of payloads and other attack methods, and we have used it in the past when learning about penetration testing. Our hope is that we can find similar exploits to those used in Cobalt Kitty within Metasploit, either ones that do pretty much what the original did, or ones that may have a similar effect on the environment.

We will continue to plan out our tools and become much more familiarized with the ones we decided to use and bring into the next sprint. Next week we will take another look at MimiKatz since it's been a while since we worked with that as well.

## Week 6

This week began with some use cases with MimiKatz as well as some issues with Metasploit (naming conventions can be difficult to decipher). We also received the rest of our VMs for our environment, so much of the rest of the week was making sure what we had was sufficient, as well as configuring the new VMs and establishing services for them. We networked each of the new VMs, along with creating administrator/sudo users and changing the hostnames. I configured the Active Directory along with installing services like DHCP and DNS.

## Week 7

This week, we continued to finish configuring the rest of our VMs. I was in charge of finalizing the Windows workstations, joining them to the domain, and setting up pointer records for DNS. I also set up a redundant distributed file system using two Windows Servercore VMs, which can both be managed right from our Active Directory VM. Unfortunately, we ran into a roadblock with the communication between the web server and the database server, which has delayed the video demonstration, since these are the last of the VMs that need to be configured.

## Week 8

This week was relatively light compared to our previous weeks. Workloads from other classes kept both of us busy for much of the week, along with family visits/traveling. We did try a number of fixes for our issue with the database server, however it's still posing a problem for us. We will finish off the week by detailing our configurations for each of the VMs since we don't have much to show for this week.

Moving forward, all we need to do is overcome our VM issue(s), and then we can dive head-first into the actual attack process utilizing our documentation and research from last semester.