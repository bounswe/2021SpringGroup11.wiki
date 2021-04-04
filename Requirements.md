
#Glossary
* **Android Application:** Software developed using Android Studio that can be distributed through Play Store. This is an instance of the interfaces in The System. //In requirements write that this shall not necessitate using the web interface

//* **Developer:** Entities that 

* **Dashboard:** A single page in the Interface customized for each user that has a collection of links.

* **Interface:** The functional component of The System that deals with representation of the logic and supplying a means of bidirectionally communicating with the infrastructure.

* **Infrastructure:** The functional component of The System that is responsible for handling, processing, recording synchronized data and making any programmed operations affecting overall functionality of the system. This is an application stack to be run on one or more computers connected to the global IP network.

* **The System:** The project in its all functional components including interface and backend.

* **Web Application:** Instance of the interface that can be run by a generic web browser. This shall be distributed on-demand through IP network using a DNS domain.

* **User:** Entity accessing The System through its interfaces and the intended utilizer of overall fuctionality of The System. Users are associated with and are represented as *accounts* in The System

* **Topic:** Abstract structure used for labelling most data flowing and being recorded in The System

* **Material:** Some documents, applications or web-links associated with some topics users may benefit by studying.

* **Effort:** Data representing a user's accomplishments specific to materials associated with some topics. 

# Functional Requirements
//behavior of system from users point of view


## Accounts
* The System *shall* provide its users access to it by means of specialized accounts.

* Access to the accounts *shall* be protected by passwords.

* The users *shall* be able to create and delete their accounts and be able to gain access if they prove identity in case they forget their password. 

## Social Interaction
* The users *should* be able to create custom pages representing their accounts and those pages that ease their access to other functionalities, like a dashboard.

* The users *should* be able to communicate with each other through messaging services that can be either one-to-one or as interest groups.

* The users *should* be able to share their comments on specific topics.


## Self-Development 

* The System *shall* supply its users with recommendation of materials.

* The users *should* be able to reliably record some topics they want to improve on.

* The users *shall* be able to reliably record and edit some goals they determine as a set of material-deadline pairs. 

* The Interface *should* provide the user with a graphical overview of their past effort.

* The Infrastructure *shall* reliably record any progress data supplied by the users grouped by materials and topics.

* The System *shall* determine and inform its users about topics they could be potentially interested.
 
* The System *should* offer a means of reliably proving realized effort and any accomplishment of a user to any third party authorized by that user.

## User Experience

* The interface *should* give its users notification messages through standard interfaces defined for each interface type.

* The users *should* be able to customize the way the notifications are sent. 

* The users *should* be able to search data assigned to topics using keywords.

# Non-Functional Requirements

* An Android Application and a Web Application *shall* be implemented as instances of the Interface.

* User account authentication *shall* be made in a cryptographically secure way. This may include salted password hashes or an external authenticalion application.

* The System *shall* express topics using semantic representation as defined in wikidata.org .

* Data that shall be reliably recorded in the Infrastructure *should* be recorded using a means of redundancy, such as using RAID.

* The Interface *shall not* require any user to give text commands for any of its functionalities. It *shall* be possible to give all commands through the interface using a grapical interface. 

* The Infrastructure *shall* have an uptime of at least %99.

* The Infrastructure *shall* have a response time of less than 1.0 second excluding network delay.

* The Infrastructure *shall* be able to support at least 10000 accounts.

* The Infrastructure *shall* be able to support at least 100 user actions per second.

* The System *shall* be compliant with GDPR.



//non-behavior related constraints on the services: timing, storage capacity, utilization, uptime etc.
//ease of use
//time to restart after failure
//target systems

//Process requirements: IDE, programming language, development method

//USE CASES? (written in UML etc. section)


// SCHEDULE AMBIGUITY REVIEW WITH A THIRD PARTY
// RANK BY IMPORTANCE
