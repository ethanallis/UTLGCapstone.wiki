# Sprint #2

## Ethan

### Deliverable Statement:

The purpose of Sprint Two is to complete two additional Unix Test Lab Guides on Fedora and OpenBSD respectively. With an additional team member being added to the project, I will continue to build the Fedora guide, which I already had some progress on before putting it on hold for changes in the last sprint put in place by the client. This Test Lab Guide on Fedora will follow the standard network structure as previous guides and will eventually include a security service section as well. The covered security service will likely be the Intrusion Detection System “Wazuh”, which I will have to conduct additional research on before implementation. The timeline of the security service implementation may push it back to the next sprint, but it will remain an objective for this sprint nonetheless.
 
### Objectives:
* Document the network design and make infographic
* Deploy remainder of Fedora VMs to VMware Workstation
* Configure remaining Fedora VMs to fill the roles of a Firewall, Domain Controller, Application Server, and Client machines
* Document the complete configuration process of the Test Lab Guide setup in AsciiDoc format
* TIME PERMITTING: Research Wazuh Intrusion Detection System
* TIME PERMITTING: Deploy Wazuh Intrusion Detection System on the Application Server machine
* TIME PERMITTING: Document the complete configuration process of the Wazuh security service setup on AsciiDoc format

***

## Liam

### Deliverable Statement:

During Sprint Period 2 I plan to complete a Unix Test Lab Guide on OpenBSD. This Test Lab Guide will follow the same network structure and setup as the previous guides setup so far being RockyLinux and Ubuntu. The security service for OpenBSD is still pending on what it will be but it's likely that it'll be done next sprint. I also plan on doing research into OpenBSD on how to setup a Firewall, Domain Controller, Application Server, and Client machines on them. 

### Objectives:
* Document the network design used for OpenBSD and make a network map.
* Setup the OpenBSD VMs on VMware Workstation. 
* Configure the OpenBSD VMs to fill the roles of a Firewall, Domain Controller, Application Server, and Client machines.
* Complete the configuration documentation in AsciiDoc format. 
* Research in how to setup OpenBSD to fill the roles of a Firewall, Domain Controller, Application Server, and Client machines.

# Sprint #3

## Ethan

### Deliverable Statement:

For the Sprint 3 period I plan to continue research and development of the Wazuh threat detection system. Documentation, while open source and community developed, is often sparse for specific use cases. I will be adding the primary Wazuh features of file integrity, vulnerability management, configuration assessment, and alerting to the most recent Fedora guide that I developed during the last Sprint period. It should be significant easier to implement Wazuh on a Fedora based operating system as opposed to some others, so I wont be anticipating any major roadblocks. I am unsure exactly how long each step of the implementation process will take, so some features may be pushed to the final sprint period. I will also be adding a template, so future contributors can add to the project with ease.
 
### Objectives:

* Finish research on Wazuh for Fedora
* Add Wazuh to Fedora Test Lab Guide Network
* Add Wazuh file integrity features
* Add Wazuh vulnerability management features
* Add Wazuh configuration assessment features
* Add Wazuh alerting features
* Document the complete configuration process of the Wazuh setup in AsciiDoc format
* Create a Test Lab Guide template in AsciiDoc

***

## Liam

### Deliverable Statement:
During Sprint Period 3 I plan to add Wazuh to OpenBSD and focus on adding the Vulnerability Detection capability. Since OpenBSD is different than other linux distros as a backup plan if adding Wazuh doesn't work out I'll be working on 2 other linux distro lab guides instead. I'm also doing research into how to add Wazuh to OpenBSD and configure the different capabilities Wazuh provides. At the end of the sprint I plan to have Wazuh added to OpenBSD and the Vulnerability Detection capability working with proper documentation on how to set this up.  

### Objectives:
* Add Wazuh to OpenBSD
* Add the Vulnerability Detection Capability 
* Confirm that Wazuh and the Vulnerability Detection Capability Works
* Complete the configuration documentation in AsciiDoc format. 
* Research on how to setup Wazuh on OpenBSD.

# Sprint #4

## Ethan

### Deliverable Statement:

For the final sprint period, sprint 4, I will complete configuration of Wazuh on the Fedora test lab guide. Last sprint I completed an initial configuration documentation and this will serve as the base for the these future developments. The remaining Wazuh features of file integrity, configuration assessment, and additional alerting functionality remain to be documented. With the initial guide completed and snapshots taken, I don't anticipate any final roadblocks. All features that were pushed back to this sprint are currently in some stage of production. Duane has also notified me of some issues with a screenshot and some instruction for the Ubuntu 20.04 LTS test lab guide which need to be updated and fixed, so this will be my primary concern before moving to the features. Lastly, organization and cleanup of this GitHub page before presentation is essential.
 
### Objectives:

* Address issues in Ubuntu 20.04 LTS guide
* Add configuration assessment functionality and documentation
* Add file integrity functionality and documentation
* Add additional alerting functionality and documentation
* Polish and prepare UTLG GitHub repository for final presentation

## Liam

### Deliverable Statement:

During this final sprint period I plan to finish off the Wazuh documentation for OpenBSD. In the last sprint period I only setup of Wazuh initially with Vulnerability Detection but I will be finishing off the remaining security services this sprint. Besides this I'll be adding more explanations into the Wazuh Ubuntu guide where I set up the Wazuh Manager on the use of some of the services used to run Wazuh like the ELK stack. Lastly, I plan to work with Ethan on cleaning up anything in the github that needs to be and preparing for the final presentation to come.

### Objectives:

* Finish setting up Wazuh security services on OpenBSD
* Add explanations on the use of the ELK stack with Wazuh on the Wazuh Manager Ubuntu guide
* Clean up the github and prepate it for the final presentation