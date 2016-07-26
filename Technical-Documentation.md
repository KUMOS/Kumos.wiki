![](https://github.com/KUMOS/Kumos/blob/master/assets/kumos_logo_horizontal.png)

<!--This wiki-document's structure is based upon the following source.
http://www.cs.tut.fi/ohj/dokumenttipohjat/pohjat/suunnittelu/hytt_drsuunnittelu.doc
Thank you for the original creators!-->

## Table of Contents

####[1. Introduction](#1-introduction)  
[1.1 The Purpose and coverage](#11-the-purpose-and-coverage)  
[1.2 Product and the environment](#12-product-and-the-environment)  
[1.3 Definitions, notations and abbreviations](#13-definitions-notations-and-abbreviations)  
[1.4 References](#14-references)  
[1.5 Document overview](#15-document-overview)  
####[2. System Overview](#20-system-overview)
[2.1 Application area's description](#21-application-areas-description)  
[2.2 System's relation with its environment](#22-systems-relation-with-its-environment)  
[2.3 Setup-environment](#23-setup-environment)  
[2.4 Software-environment](#24-software-environment)  
[2.5 Solution's essential preconditions](#25-solutions-essential-preconditions)  
[2.6 Contracts and standards](#26-contracts-and-standards)  
####[3. Description of the Architecture](#3-description-of-the-architecture) 
[3.1 Software architecture, modules and processes](#31-software-architecture-modules-processes-and-designing-principles)  
[3.2 Database architecture](#32-database-architecture)  
[3.3 Error and exception handling](#33-error-and-exception-handling)   
####[4. Prefabricated parts and special technical solutions](#4-prefabricated-parts-and-special-technical-solutions)
####[5. Abandoned implementation options](#5-abandoned-implementation-options)
####[6. Thoughts on follow-up development](#6-thoughts-on-follow-up-development)
####[7. Additionally: open thoughts](#7-additionally-open-thoughts)

***

#1. Introduction
<!--
This chapter gives an overview of the design.
-->

##1.1 The Purpose and coverage
<!--
Introducing the purpose of this document and giving answer to the following questions: Why it has been made? For what purpose it has been made for? Who is it made for?
A list for all the things that are examined in the document; especially if the reader isn't used to reading design documents.
-->
This documentation is the official Technical Documentation of the Kumos Cloud Services. Technical Documentation is about Kumos' part in the Project during the summer of 2016 and shall contain all needed information about Kumos' Cloud Services during the Project.

Technical Documentation is public, designed to guide users to a better understanding of what the Project was all about. We specialize in Kumos in this documentation, but other teams, IoTitude being the 'client' and Overflow as the SDN operator, are also mentioned in the process. 

##1.2 Product and the environment
<!--
Product name, purpose and goals. Cover product's work environment generally: for example, PC, Windows98 and local network.
-->
The product is a Cloud Service, designed to function as a platform for other services, such as Kaa, Baasbox and Cassandra. These services are used by IoTitude for their own applications. Kumos' goal is to provide a stable, fast and reliable Cloud for the customers.

Working environment is a Cloud, constructed around Rancher. Cloud is formed with an amount of machines, acting as Slaves, which all run a Service given to them by Rancher Master. The network for the Cloud is provided by Overflow. The Cloud runs on Ubuntu 14.04 Server version.

##1.3 Definitions, notations and abbreviations
<!--
Explaining all the words and concepts (in alphabetical order), that aren't familiar with the reader(s), or can that cause confusion. It is preferred that these words and concepts are introduced in alphabetical order. For example from ASCII-character set it is defined whether it is 7-bit (e.g ISO 10646) or 8-bit (e.g ISO 8859-1).
-->

Technical Documentation contains some words and concepts that may not be so obvious. Therefore this chapter includes the definitions of the unfamiliar words and concepts in alphabetic order.

- Words and Concepts
  - DHCP
    - Dynamic Host Configuration Protocol, used to configure IP addresses with server machines
  - Docker
    - Docker Engine 1.11.1 - 1.11.2, Docker Compose 1.7.0
	- Used to make containers that are used in Rancher
  - Rancher
    - Rancher 1.0.0 - 1.1.0, a technology used to construct and maintain the Cloud	
  - SDN
    - Software Defined Network, network can be configured with Python language
  - Ubuntu 14.04
    - Linux operating system, server edition was used

<!--
##1.4 References
Listing all references from other sources (documents, standards, manuals, style guidelines etc.) in alphabetical order.
Name, version, date and source should be found from references. Reference examples:

-Documents, that have be references (e.g definition)
-Documents concerning the system or its building
-Additional information
-(coding)style guidelines.
-Whether the design doesn't cover the whole definition, it is mentioned here. At the same time it is clarified whether other documents of the designing phase do exist.
e.g database or user interface design could've been separated as an own document.

##1.5 Document overview
Overview of the document's structure, content and organizing; what each chapter is about. This is important especially if the reader isn't used to reading design documents.  Whether the first chapter is, in its entirety, in the same page as this section (1.5 Document overview) or it is very short, it needs no mention in this section. Instead you can start from chapter 2. Each chapter's content should give more insight about the subject than the chapter's entry in the table of contents. All possible supplements are illustrated here, e.g supplements 1-4 contain system's main class diagrams.
-->

***

# 2. System overview
<!--
Chapter presents an overview of the system that is being established, introduction to the client's environment and application area.
-->

The Cloud Service functions as a platform for different services and applications. This Cloud is used by IoTitude to run their services, which are needed for their applications. Kumos provides room from the Cloud for IoTitude and it's applications.

##2.1 Application area's description
<!--
Describing the environment for which the product or system is designed for. e.g Tampere University of Techonology's
the student affairs office's hall reserving system.
-->

The Cloud is designed to be used in the Challenge Factory Project during the summer of 2016.

##2.2 System's relation with its environment
<!--
Define what the system does in this environment, and does the described system use other programs of systems.
-->

The Cloud Service functions as a platform for the services needed by the IoTitude. The network for the Cloud is provided by the operator Overflow.

##2.3 Setup-environment
<!--
Describing the setup environment, where the system runs. e.g what peripheral devices are required, what is expected of the system unit, what features does the program utilize, what setup features limit technical solutions and how are the connections to other computers.
-->

The Cloud is formed with an amount of machines, which all have Ubuntu 14.04 Server version installed. The Rancher is installed on the machines, along with the Docker for container usage. One of the machines acts as a Rancher Master, while the others are the Slaves, which actually run the services. The Slaves are expected to be stable in order to achieve a good Cloud Infrastructure. All of this can be done with just one script, which installs Ubuntu 14.04 Server, Docker and Rancher.

The network is provided by SDN operator Overflow. Network comes through Kumos' router and goes to DHCP machine, which then continues to the switch. The switch provides the network to all Rancher machines. Another cable comes from the same operator and connects straight to a computer, which acts as a 'client machine' for testing purposes.

##2.4 Software-environment
<!--
Describing the system's software-environment with exact versions: operating system, compiler, other tools, database software, data communications software, internet browser, connections with other software and applications as well as other programs that are running simultaneously with the system. Explaining the developing- and testing environment if necessary.
-->

The Software environment for the Cloud is described below in a list form.

**Software environment**
- Operating system
  - Linux Ubuntu 14.04 Server version
- Used tools
  - Rancher v1.0.0 and v1.1.0
  - Docker Engine v1.11.1 - v1.11.2 and Docker Compose v1.7.0
- Database software
  - No real database, all data used to form the Cloud can be found in Github.
- Data communications software
  - We use Github to transfer data between machines and to construct the Cloud.
- Internet browser
  - Both Mozilla Firefox v47.0 and Google Chrome v51.0 were used.
- Services that are run in the Cloud. There were various versions of each.
  - Cassandra
  - Kaa
     - MariaDB
     - Zookeeper
  - Zeppelin
  - BaasBox
  - Jenkins
  - Wordpress

The Cloud functions as a platform for the services needed by IoTitude. The services communicate with each other, for example Kaa and Cassandra need to be able to communicate together in order to work properly. All communications are handled with links between the containers in the Rancher environment. All needed services run simultaneously on the Rancher Slaves and therefore the links between them is established and maintained correctly.

##2.5 Solutions essential preconditions
<!--
Mentioning the essential preconditions. They are often demands of the client. They can be e.g implementing equipment, software, laws or regulations, response time, legitimacy, security and programming language. Here can be also mentioned a guide to the document and the code's comments, variables and functions.
-->

Some demands for the Cloud Service were made by the client IoTitude. The demands for the Kumos' Cloud are described below in a list form.

**Essential preconditions**
- Equipment
  - No restrictions were made about the equipment. Used machines were basic computers from the Server Room.
- Software
  - Only restrictions were that the Cloud would use Rancher and also run on Linux operating system. The Cloud Service was also supposed to be stable.
- Laws and regulations
  - No laws nor regulations were separately made, the Cloud was constructed under normal Project standards.
- Response time
  - Response time was demanded to be as quick as the Rancher could be. No real response times were given.
- Security
  - Demands were made about the security of the Cloud. It was made to be safe environment for the IoTitude to work with. No outsiders were allowed inside the Cloud.
- Programming language
  - No demands were given of the programming language, Python was mainly used when such was needed.

<!--
##2.6 Contracts and standards
If any methods (design methods, depiction styles, documentation models etc.) are used against agreements or standards, they are mentioned. Describing possible pre-made parts and their naming conventions (a reference to supplement or documentation, if necessary). Any directives, authority orders or guidelines are mentioned if they affect the designing.
Here they can be mentioned by name and in section 1.5 their source in full detail. If necessary it should be also mentioned whether the project documentation is confidential or not. Sharing, storing, deleting of old versions etc. are things related to confidentiality.
-->

***

# 3. Description of the architecture
<!--
This is the designing document's most important section. This chapter holds all the things that everyone working with the implementation of the system must know and understand. Chapter depicts (with justification), among other things, designing principles, technology choices and software architecture in general. Dividing into subsections in the way this chapter presents might not be the most optimal, instead it should be considered what would be the most rational order to presenting the contents of this chapter. E.g sections 3.1 and 3.2 should be merged sometimes.
-->

The following chapters will contain overview of the architecture of our Cloud hardware, software and services. 

<!--
##3.1 Designing principles
This section represents the "basic philosophy" of the implementation of the system that is being developed. Philosophy defines a simple set of basic concepts and rules, by which some of the designing decisions of the present and future are made. Basic concepts and rules can be related to some of the section 3.2's architecture description's essential modules so firmly, that their description should be moved here (or even merge sections 3.1 and 3.2). Technology choices and be part of the "rules" as well. Philosophy can be thought as containing the things about the system's implementation that are most likely going stay unchanged during the whole project. Philosophy eases communication between the executors and standardize the designing solutions in different parts of the system. For example:

Control system is implemented in a micro controller without operating system support.
The system is divided into following: hardware-abstraction level, operating system level and application module level.
The purpose of the hardware-abstraction level is to hide the used circuit card's feature, so that the implementing platform is changeable later if necessary.
Operating system executes the scheduling and abortion handling of the application module level.
Application module level's modules are either passive (libraries) or active (processes). Examples of the module types are found in e.g reference x, which contains skeletons of their code.
For each external abortion source, an active application module which handles abortion is defined.
E.g class and event sequence charts can be used to clarify the description.
-->


##3.1 Software architecture, modules, processes and designing principles.
<!--
This section portrays in great detail the software's division into subsystems, programs, processes, modules, packages and/or classes. Also communication between the modules is depicted by event sequence charts. "Premade parts", aka parts that are from elsewhere "as is" or as edited, should be separated from the modules. These matters can be depicted in e.g a module chart with different emphasis.
Here you can also show different naming conventions, references to style guide etc. all things that are related to the implementation of the modules.
-->


The basis of our Cloud is a cluster of PCs in a private subnet. Hardware is be provided to us by JAMK and consists of few dozen desktop computers. Atop of these computers we will run Rancher Cloud. One of the computers will act as a Rancher master and rest will be slaves. 

In addition there is a server with DHCP and PXEboot services and one computer will act as an router. In the Rancher cloud we provide following services to IoTitude: Kaa, Cassandra, Baasbox and access to Rancher administration tools. All data traffic goes through Overflow's SDN network and with their co-operation we provide domain names to the services. 

We provide expertise with Docker containers and their deployment to Rancher environment to all our customers. 

##3.2 Database architecture
<!--
This section presents files and databases, division into files and/or databases, links between files and databases, the organizing of files and databases, used database software (if there is), protection, recovery, insurance, maintenance, administration. Structure of the files and databases should be described (e.g charts aka relation depictions, if the implementation is done via relational database). In the design document, data content descriptions are converted into descriptions of the physical database. E.g when using a relational database, all the possible inheritance- and other relations of the definition document's data content are "unpacked" here. Also all the indexes required for the navigation are defined. Based of the description, one should be able to write the database when creating the necessary SQL-language's, create table- and create index- statements. Database solutions and files are depicted:

Solution overview, databases, files and relations between them
software and systems using the database
database's support software (e.g insurance, recovery, testing)
of databases and files
database structure (class diagram with explanation)
descriptions of the file's structs' fields and database's  tables:
field name or ID
meaning of the field
field length and shape
allowed values type
processing- and calculation rules
relations with other files
updating criteria and habits
status requirements
administration aspects
insurance aspects
safety aspects
-->

As databases for our Cloud we use Github, DockerHub and Ubuntu-servers.

From Github we get our scripts and docker composes, from Dockerhub our Docker builds and utility from Ubuntu-servers. 

##3.3 Error and exception handling
<!--
Error and exception handling on a general (architectural) level. In chapter 4 it is depicted in detail on a modular level.
Error message texts should be attached in the design phase (it would be better to think about them already in definition phase). In regards of exception handling, following matters should be taken into consideration:

general exception handling rules
general modules to handle errors
detection of error messages
storing of error messages (memory, disk)
grouping of error messages (seriousness, user or system)

error message texts. Execution in abnormal situations belongs to the definition document, but in should be taken into consideration at the latest in the design phase. E.g how the system acts during power shortage: "does it stand up itself" or "does it get stuck"
-->

***

<!--
# 4. Module/Class/Process-descriptions
This chapter's chapter structure is designed to fit the program's architecture: If one-dimensional division is enough, the portrayed method should be used (4.1 Module X, 4.2 Module Y...). If the program is divided e.g in packages, which contain several classes, it is recommended to make an own section for each package, whose subsection each class is described.
In extensive undertakings each package's or subsystem's internal structure is written on a separate design document. Of each module their function, connections to other parts, interface and implementation aspects are presented. Technical details must be explained so thoroughly, that by their description you can perform module testing as black box testing.

##4.1 Module X (of each module, an own subsection 4.i)

###4.1.1 Module overview

Module name: module type: (class, function, process, package, subsystem, library) Overview: short description of the module - why does it exist, what it does. Clients: what/which types of parts of the system need this part's services (in case of a general use component this section is missing). Relations and connections to other modules: Short description, how the module takes advantage of other modules and services in its environment (can often be merged into overview).

###4.1.2. Interface in general

General description of the services and interface functions the module provides (e.g handling of error situations). In some cases it is recommended to give examples of module's usage by describing the communication between the client and the module e.g via an event-sequence chart. Mentions of the possible public constants of the interface etc. definitions, possible capacity limits and changing them, status info stored by the module etc.

###4.1.3 Interface functions

Here, in each subsection, is described each interface function separately.

Function name
Function parameters and return value.
Operation: what the function does.
Pre-terms: describe what each program's state has to be before the function call
Post-terms: describe what each program's state has the be after the function call (side effects?)
Error situations: exceptions and other error situations, operation when pre-terms do not apply when called.

###4.1.4 Implementation of the module

Can be given orders for implementations when necessary. For example:

Thoughts about the implementation of the inner databases.
Thoughts about the algorithms that are being used.
Known possibly re-usable components.
Whether the module is complex, you can use pseudo code, activity charts etc. A separate module-design document can be made if necessary.

###4.1.5 Error handling

Description of the handling of errors and exceptions on a modular level.
-->

***

##4. Prefabricated parts and special technical solutions
<!--
In the event that there are prefabricated parts or so called external component, the following is reported:

From where they have been received
To where are they set
Usage
Other relevant information (so that someone else could build the implementation). In the event that some things deviate from the usual working methods of the project. "Solutions that deviate from the traditional methods of the field", of which an employee of the field might not guess instantly. E.g following thing, provided that it is necessary:

protection, safety
insurance
recovery
maintenance
flexibility
portability or mobility. Especially if some special or deviating method to do something. Tools that are being used for the implementation can also be mentioned here, in the event that is really relevant to mention already in this (design) stage (rare and not recommended, e.g B-translator's version 2.77 which supports D-library 4.56). Project plan should have accurate information in regards of the tools. For example whether the program can recover automatically after a power outage or from operating system "crashing"?
-->

***

##5. Abandoned implementation options
<!--
Thought but abandoned execution options are recommended to document with justifications to some chapter or section with dates. Then the next reader of the document can see the alternative solutions that have been thought of. Also if you are going to read the design document later it can be hard to recall what things had been thought of when creating the system.

In the conclusion of the project, the abandoned implementation options are gathered.
-->

We tried using GMRL as OS for our Clouds cluster of computers, but they dropped our of our rancher cluster. Rancher also had trouble utilizing PCs hard disks, probably related to GMRL being a linux that is installed in RAM. 

We considered using pfSense as a gateway router, but ended up using Ubuntu-server instead.

***

##6. Thoughts of follow-up development
<!--
Useful thoughts collected during the project, which aren't designed more accurately or implemented considering the limitations (lack of time, money, resources or skills) of this project. Thoughts on follow-up development should be numbered so that referencing to them would be easier later. Date and proposer's name(initials) help in the post mortem, if the project surprisingly ends up receiving additional funding for follow-up development later. At the end of the project this chapter is collected in the end of the project plan. Thoughts on follow-up development could also be portrayed as an own supplement.
-->

With more resources it would be interesting to try a decentralized cluster with multiple locations of Ranchers slaves. 

Getting rid of the single point of failure in Ranchers master would be important.

General automating of service deployment. 

Competent utilization of Cassandra. 

Some level of Cyber security would most likely be necessary. 

***

##7. Additionally: open thoughts
<!--
This chapter is unofficial and it shouldn't exist at the end of the project. Open, or things that require resolution, are marked here during the project's lifetime, so that they could be remembered to resolve before document's completion. -->

