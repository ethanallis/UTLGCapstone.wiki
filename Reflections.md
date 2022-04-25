# This document contains a persistent list of reflections on Capstone progress as the semester continues.

# Ethan's Reflections
## 01/30/2022

This week was mostly housekeeping stuff. Finalizing client expectations and setting up infrastructure so that work can continue in the near future. My original plans for Sprint One have been changed, or at least pushed back. In preparation for the client getting other students to add security services to the guides I have already completed, he requested that I look over my existing guides and finalize the edits for deployment to the main project GitHub. This was intended to be done during Spring Three of Four, so it messes with the time table a little bit. Regardless, I will continue to adhere to the requests of the client and prepare the guides to be finalized. Additionally, the client also requested that I look over the Centos 7 guide that was completed before I began work on the project, which may take up the rest of the time in this first sprint.

## 02/06/2022

This week, the client and I established a future goal for the next sprint. Instead of Fedora, I will be building a new guide for OpenBSD as per his instruction. Though I already bad the beginnings of a Fedora guide in the works, I think an OpenBSD guide will prove more interesting. It is also a better fit, considering there are guides on two Fedora based operating systems already. Since the meeting with the professor I have almost completed my testing for Cento7 and I expect the changes to the existing guide to be minimal. After I complete this step, the only things left will be to prepare a ModSecurity and Nginx guide for Ubuntu 20.04 LTS, and then ship those existing guides to the production GitHub repository.

## 02/13/2022

This week was a major work sprint. I finished my testing for the existing Centos 7 guide pretty early into the week and then moved on to improving the Ubuntu 20.04 LTS guide and refining it. I also did this for the other Rocky Linux 8 guide as well. The major time consumer was re-establishing a base guide platform for Ubuntu. I had previously deleted some machines used in the lab guides to save space on my computer, so I had a bit of time taken up by getting the network back to working order. This went fairly quickly though because I had excellent documentation to help me do it. After that, I set up my ModSecurity and Nginx documentation page as well as Apache. These took up the remainder of my working time and I ran into significant problems with package dependencies. I eventually managed to fix these issues and complete all objectives I had for this sprint. Lastly I will report to Duane, letting him know that he can publish my guides on the main public GitHub repository, so his students can start adding additional security services too.

## 02/20/2022

This week was more light for workload, and more focused on reorganization and getting proper direction from the client. Halfway through the week the client, Duane, met with me and announced that a new team member would be added to my project. This new team member would be Liam, who was also working with Duane for previous parts of his Capstone project and whose documentation you can find accompanying mine in many parts of the project. Apparently we were working on somewhat similar projects for Duane and he felt it best if we work together, which I am totally on board for. More help for the Unix Test Lab Guide Project is always welcome. We also exchanged ideas with the client and hashed out an effective plan for this sprint. With double the people we can cover double the material. Liam will be developing the new OpenBSD guide for the newest release, while I have been given the task to resume work on the Fedora guide I had made some progress on last sprint. Overall I think we make an effective team.

## 02/27/2022

This week I was tackling a lot of the work needed to complete the Fedora Test Lab Guide. I completed deployment of all remaining VMs to VMWare Workstation and also completed configuration of DNS and DHCP services to the Domain Controller machine. Completion of the GUI client machine & application server hosting Apache are well underway and may actually be completed ahead of time. This is no doubt due to the progress I had already made on the Fedora guide last sprint before temporarily putting it on hold for other objectives. Additionally, thanks to that significant progress I have been able to start my research on the security service I am intending to implement for next sprint called Wazuh. The client also noted that there is a student I could potentially reach out to for help regarding Wazuh. Other than the items listed, progress remains smooth on all fronts.

## 03/6/2022

This week was mostly tidying up the tail end of this sprint. I had done the bulk of the work last week, so this week was mostly just making sure the document looked nice, read well and was accurate. I had a slight issue with DNS that set me back a couple of hours before I was able to film the demo video, but I fixed the issue in the end. I also spent a significant amount of time looking into Wazuh a bit more, as it is likely my next step for the coming sprint. Liam and I met with Professor Eastman this week to have a check in on how things were going, and we were happy to report all is well. I also took a look at Liam's guide and was impressed that he managed to pick up and apply the format I created very well! Overall I am excited about the milestone of being halfway through this semesters completion!

## 03/13/2022

This week was primarily a planning phase, as Liam and I transition from completing Test Lab Guides, to working on security services for the remainder of this sprint, and probably the next one as well. Communication with Duane took a little longer than we expected for several reasons, but in the end he recommended Liam and I both pursue setting up and documenting Wazuh for the most recent guide that we completed respectively. For Liam this would be OpenBSD, which I don't envy him for, and for me it would be Fedora. Duane also mentioned that I should create a universal template in AsciiDoc format for the Test Lab Guides, so that any future collaborators can add new guides very easily. To see the specific goals for Wazuh on the Fedora system, see the project board or Sprint 3 objective page.

## 03/27/2022 
This week transitioned from planning to implementation. I have completed the majority of the research on the components of Wazuh I want to implement this sprint period. Those being Alerting and File Integrity if I have time. I have rolled back my Fedora environment from some light testing I was doing using the power of snapshots. Documentation for Fedora based operating systems is certainly not as bad as I imagine there is for OpenBSD, however I still have to comb through quite a bit of documentation to get what I am looking for. I expect the majority of the legwork will be done this coming week.

## 04/3/2022

This week I was able to finish the documentation and testing for the Wazuh manager and Wazuh agents. Using templates I was also able to initialize Wazuh vulnerability detection. I had some initial problems with some of my configurations interfering with the DNS server for very silly reasons, but I managed to solve that issue in good time. After that I worked on completing a template for the Test Lab Guides so that anyone can replicate the work Liam and I are doing. The latter half of this week was occupied by Wazuh configuration, which has grown on me. I am becoming a true fan of the software and I can't wait to look at what more it can do in the coming final sprint.

## 04/13/2022

The week prior to this one Liam and I mainly worked on organization and planning with the Client, Duane. We ironed out his final expectations for this final sprint and calculated what could be completed in the shortening time frame. This week up until this point I mainly have been working on re-deploying Ubuntu architecture to fix the issue with the Ubuntu 20.04 LTS guide. I have completed some of the research for the remaining Wazuh features listed on the Objective page for this sprint. The next steps are implementation.

## 04/19/2022

This week I finished research on the remaining features I plan to add to Wazuh and started work on all phases. All alerting features have been successfully configured to my satisfaction, and configuration assessment is progressing rapidly. After I finish work on that, the last thing I have to do is add some file integrity features in accordance with Duane's instructions. I have already re-established a working copy of the Ubuntu 20.04 LTS infrastructure and have implemented my fix for the identified problems. After I complete the rest of the mentioned steps above, likely toward the end of this week, Liam and I will look over our content on GitHub to ensure it is of great quality. I still anticipate no major roadblocks.

## 04/24/2022

This week I finally finished all main objectives for the Unix Test Lab Guide capstone project. I am very very happy to have completed almost everything to perfection on these series of guides, and I am glad to have shared this experience with Liam. As planned, the majority of the work this week was implementing the remaining Wazuh features that Duane instructed us to look into. This included the vulnerability/configuration assessment, file integrity and the active response features. These were enabled and configured in the Wazuh Manager and Wazuh Agent ossec.conf files, and I created a custom rule to block SSH attacks leveraging the mentioned active response features. There were no major challenges, as all major parts were at least documented on a basic level within the official Wazuh website. I expect Liam and I will still have some minor cleanup and polish to do on the GitHub page before we present the project on Thursday, but that is minor work that can be completed very quickly.

***
# Liam's Reflections
## 02/20/2022

This week I met with Duane and Ethan on Wednesday where Duane asked me to work with Ethan on the Unix Test Lab Guide Project. I am more than happy to collaborate with Ethan on this project as it's similar to the one I was previously working on and is also going to help with setting up the infrastructure for future labs to be done on. Since Wednesday I've been doing more research into OpenBSD and how to set it up. Ethan and I have been communicating over Discord and discussing the project and any questions either of us have. I look forward to working with Ethan on this project and working through any challenges we may come across. 

## 02/27/2022

This week I set up the OpenBSD vms on VMWare Workstation to start working through the steps for the lab guide on OpenBSD. I also configured the Firewall with DHCP and NAT rules. I've also setup the Domain Controller/DC and networked it to be able to reach out to the internet. I'm currently working on setting up DNS and the Apache Server next. So far everything has been going as planned without any issues and is set to be completed by the end of the Sprint period. 

## 03/6/2022

This week I finished off the documentation for creating the OpenBSD 7.0 lab guide. I finished configuring the DNS and Apache server and networked the Client. I reflected this in the lab guide on how to properly set everything up for OpenBSD 7.0. As this is the end of the sprint period I've met all the goals that I've set on finishing off the OpenBSD lab guide. Next sprint will likely be on the security service for OpenBSD and Ethan and I will be meeting with Duane soon to discuss this. 

## 03/13/2022

This week not much was done since Spring Break was coming up and Ethan and I were working on figuring out the security service we're doing for this sprint. After hearing back from Duane it was decided to do Wazuh for the security service and continue to do Wazuh until the end of the semester. This would be for OpenBSD and demonstrating on how to add Wazuh and use file integrity monitoring, vulnerability detection, configuration assessment, and the alerting features for each one. For this sprint I plan to look into doing Vulnerability Detection on OpenBSD but further research is needed to see if it'll work out since the BSDs are different. It was mentioned by Duane that if Wazuh doesn't work out on OpenBSD then it's an option to do 2 other linux distro lab guides.

## 03/27/2022 

This week I started looking into how to install the Wazzuh Agents on OpenBSD. I found some documentation on how to setup wazuh but most of it doesn't pertain to OpenBSD. I'm still looking into ways to install it on there since OpenBSD uses pkg_add to install packages but a majority of the documentation I have found on how to install wazuh is for Yum or Apt. The only hope that I've found is downloading a file and unzipping it then installing it on OpenBSD but I'm still trying to find the right package to use. 

## 04/3/2022

This week I finished the documentation for setting up the Wazuh Manager on Ubuntu 20.04 and the Wazuh Agent on OpenBSD. There was a slight change of plans since the Wazuh Manager isn't supported on the BSD distros so after confirming with Duane I set it up on Ubuntu and then connected the Wazuh Agent on OpenBSD that way. While trying to find information on how to install the Wazuh Agent on OpenBSD it wasn't easy finding information on how to install it but once I found the right resources it wasn't a difficult install. Although the biggest issue was with the compiler not properly working and having to edit a file to fix this issue. There was very little information on how to fix the issue with the compiler but I luckily got help from those in Wazuh's slack channel which gave me the right steps on how to fix it.  

## 04/13/2022

Last week Ethan and I spoke with Duane on his expectation on what he's looking for at the end of this sprint. During this week I looked into how to setup the remaining Wazuh security services on OpenBSD and reflecting those changes on the Wazuh Manager setup on Ubuntu. So far I haven't run into any issues and going into next week I'll be implementing the remaining security services and finishing off the documentation for them. 

## 04/19/2022

During this week I setup the remaining security services for Wazuh on OpenBSD and added the config changes to make sure they're enabled on the Wazuh Manager too so it's properly receiving the alerts. Since I've confirmed the working setup I'll be adding this into the documentation for both the OpenBSD and Ubuntu Wazuh guides. I've started adding this to the documentation and I'm still on track to finish off the sprint with everything I had planned to do during it.  

## 04/24/2022

This week I finished doing the documentation for the rest of the Wazuh Security Modules. I added Active Response and File Integrity monitoring as the rest of the other modules for Wazuh were already added by default except Vulnerability Scanning which was added last sprint. I also added explanations on the Wazuh Manager Lab Guide for Elasticsearch, Filebeat, and Kibana on what each of those services do. Overall for this sprint I completed all the objectives I planned to complete successfully.
