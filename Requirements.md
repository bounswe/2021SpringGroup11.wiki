_**Revision 1.2 - Status: Draft**_

This revision is made as the fulfillment of the improvement proposal [#85](https://github.com/bounswe/2021SpringGroup11/issues/85)

_Notice:_ Keywords "should", "shall", "should not", "shall not" are used in accordance with [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

**Questions:**
* How should the users with admin privilages determined?
* Chromium versions we should support
* 1.3.5- Conditions for unban
* Selman says collective path is feature creep and will risk finishing the implementation.


# Glossary

* **Admin:** Some users who have the privilege of banning other users.

* **Android Application:** Software developed using Android Studio that can be distributed through Play Store. This is an instance of the interfaces in The System. 

* **Ballot:** An object that displays the number of votes with each of positive and negative attributes and exposes a way for any user to add a new vote with positive or negative attributes.

* **Challenge-Response Authentication:** A service internal or external to The System that proves the entity causing requests of interacting with The System is indeed a human.

* **Collective Resource:** Similar to Resource with the additional set called roles, also with additional functionality of creating teams of one User associated with a role and providing Resource functionalities for each of the roles in the team.

* **Dashboard:** A single page in the Interface customized for each user that has a collection of links.

* **Effort:** Data representing a user's accomplishments specific to materials associated with some topics. 

* **Infrastructure:** The functional component of The System that is responsible for handling, processing, recording synchronized data and making any programmed operations affecting overall functionality of the system. This is an application stack to be run on one or more computers connected to the global IP network.

* **Interface:** The functional component of The System that deals with representation of the logic and supplying a means of bidirectionally communicating with the infrastructure.

* **Material:** Some documents, applications or web-links associated with some topics users may benefit by studying.

* **Milestone:** An atomic objective in a path resource typically associated with a material.

* **Path Resource:** Similar to resource with the additional set called milestones, providing mark functionalities of the Resource for each of milestones separately.

* **Resource:** Container for material providing functionality to follow, mark as in progress, mark as finished and comment threads.

* **Role:** An atomic objective in a collective resource typically associated with a material.

* **Scheduled Resource:** Similar to path resource with each milestone associated with a period measured since the initial mark-in-progress event of the Scheduled resource.

* **The System:** The project in its all functional components including interface and back end.

* **Topic:** Abstract structure used for labeling most data flowing and being recorded in The System

* **User:** Entity accessing The System through its interfaces and the intended utilizer of overall functionality of The System. Users are associated with and are represented as *accounts* in The System

* **User Identifier:** A [ISO/IEC 10646:2009](http://www.unicode.org/L2/L2010/10038-fcd10646-main.pdf) string that is associated with a user and is unique to that user.

* **Verified Contact:** Means of communication assumed to be accessible only by the User in real life which was proven by the user during signing up to be accessible by it.

* **Web Application:** Instance of the interface that can be run by a generic web browser. This shall be distributed on-demand through IP network using a DNS domain.


# 1. Functional Requirements

## 1.1. Accounts
* **1.1.1.** Access to the accounts *shall* be protected by passwords.
    * **1.1.1.1.** Passwords *shall* be hashed before being stored and verified using a NIST-approved cryptographically secure hash function using a salt that depends on the exact user and a system-wide nonce acquired from a reliable entropy source.
    * **1.1.1.2.** A certain number of trials of logging in giving a valid verified contact and some invalid
 passwords *should* require a re-verification of that verified contact.
    * **1.1.1.3.** A certain number of trials of logging in giving a valid verified contact and some invalid
 passwords *should* require a means of challenge-response authentication.


* **1.1.2.** The System *shall* provide its users access to it by means of specialized accounts.
    * **1.1.2.1.** User identifier while logging in to the account *shall* be at least one of the following kinds of verified contacts in addition to the password: verified contact e-mail address, verified contact mobile phone number, verified contact Google Account.
    * **1.1.2.1.** At most one of each kind of verified contacts *shall* be associated with each User.

* **1.1.3.** The users *shall* be able to create and delete their accounts and be able to gain access if they prove identity in case they forget their password. 
    * **1.1.3.1.** This process *should* require challenge-response authentication.
    * **1.1.3.2.** Proving identity *shall* be by proving accessibility of any one of the verified contacts associated with the user by the user.
    * **1.1.3.3.** Proving accessibility to a verified contact by the user *shall* be by means of sending a secret message with a high entropy to that contact through a secure channel and expecting the user to supply the same message to the System.


* **1.1.4.** Some users *shall* have admin privilege.
    * **1.1.4.1.** Verified contacts of users having admin privileges at the time of initialization of a certain version The System *shall* be hard-coded in the source code of The System.
    * **1.1.4.2.** There *should* exist a means of renouncing admin privileges of users. If this exists, renouncement *shall* happen if and only if following a majority vote of other admins.
    * **1.1.4.3.** There *should* exist a means of rewarding admin privileges for users. If this exists, rewarding *shall* happen if and only if following a majority vote of other admins.

* **1.1.5.** Every user *shall* be associated with a user identifier.
    * **1.1.5.1.** A user identifier *shall* be determined by the user at the time of creation of the account.
    * **1.1.5.2.** The user identifier *shall* be unique to the user.
        * **1.1.5.2.1.** An user identifier associated with a deleted account, or an user identifier that is not associated with any account anymore for any reason *shall not* be made available for new accounts.
    * **1.1.5.3.** It *should not* be possible to alter the user identifier associated with an account.


## 1.2. Self-Development
* **1.2.1.** The Infrastructure *shall* reliably record any progress data supplied by the users grouped by materials and topics.
    * **1.2.1.1.** The Interface *should* display at least one central statistic of this information grouped by materials and topics.
    * **1.2.1.2.** The Interface *should* display progress data associated by a user to the users associated with that user.

* **1.2.2.** The Interface *should* provide the user with a graphical overview of their past effort.
    * **1.2.2.1.** There *should* be a page associated with each user that provides this information.

* **1.2.3.** The System *shall* determine and inform its users about topics they could be potentially interested.
    * **1.2.3.1.** The Interface *shall* provide a page that the users can intentionally navigate to and see this information that may also contain other functionality.

* **1.2.4.** The System *shall* supply its users with recommendation of resources.
    * **1.2.4.1.** The Interface *shall* provide a page that the users can intentionally navigate to and see this information that may also contain other functionality.


* **1.2.5.** The System *should* offer a means of reliably proving realized effort and any accomplishment of a user to any third party authorized by that user.


* **1.2.6.** The users *shall* be able to reliably record and edit some objectives they determine as a set of material-deadline pairs. 
    * **1.2.6.1.** The Interface *should* mark the resources allowing this functionality as a path resource and make it possible to discern from other types of resources.

* **1.2.7.** The users *should* be able to reliably record topics they want to improve on, or break/develop a habit.
    * **1.2.8.

* **1.2.8.** The users *shall* be able to work on their determined objectives as a group. 
    * **1.2.8.1.** The Interface *should* mark the resources allowing this functionality as a collective resource and make it possible to discern from other types of resources.
    * **1.2.8.2.** Users *should* be able to create private instances of collective resources that can be only visible to users that are invited to this resource by other users.
        * **1.2.8.2.1.** The interface *shall* define a means of inviting other users by user identifier to the users that    

* **1.2.9.** Different classes of resources (collective resource, path resource, scheduled resource) *should not* have mutual exclusivity. A resource can be labelled with any subset of these classes (including none).


## 1.3. Social Interaction

* **1.3.1.** The users *should* be able to modify custom pages representing their accounts and those pages that ease their access to other functionalities, like a dashboard.

* **1.3.2.** The users *should* be able to share their accomplishments and preferred topics via other applications.
    * **1.3.2.1.** If implemented, this *shall* include at least a short URL that can be shared on different platforms with use of the methods supplied by the operating system the user uses to connect to the Interface.


* **1.3.3.** The users *should* be able to share their comments on specific topics or resources.
    * **1.3.3.1.** A comment list is a list of comments which *shall* be displayed in an aligned fashion.
    * **1.3.3.2.** A comment *shall* be able to have a comment list associated with it, which *should* have nested aligning with respect to the owning comment.
    * **1.3.3.3.** Any comment *shall* have a timestamp showing creation time that *shall* be displayed by the Interface in the time zone and preferred format of the user's operating system.
    * **1.3.3.4.** Any comment *shall* display user identifier of the user that posted that comment. 
        * **1.3.3.4.1.** If a user account is deleted, user identifier associated with a comment *shall* become "deleted user".
    * **1.3.3.5.** Any user *shall* have the option to delete any comment posted by that user.
        *  **1.3.3.5.1.** If a comment is deleted by the posting user and there exists a nonempty comment list associated with it, then the Interface *shall* display the deleted parent comment as the message "deleted comment".
    * **1.3.3.6.** A comment *should* have a ballot associated with it.


* **1.3.4.** The users *should* be able to search for other users.
    * **1.3.4.1.** Searching users by the topics associated with the resources associated with the users *should* be possible.
    * **1.3.4.2.** Searching users by user identifier *should* be possible.

* **1.3.5.** Admins *shall* be able to ban other users.
    * **1.3.5.1.** Banned users *shall* be restricted from logging in their accounts.
        * **1.3.5.1.1.** In the case banned users try to access their accounts and are banned, The Interface *should* show a notification of banning following a successful attempt of authentication.

* **1.3.6.** Users *shall* be able to mark any resource, topic, role or milestone as "in progress", "following" or "done".
    * **1.3.6.1.** The interface *shall* provide a means of marking and unmarking.
    * **1.3.6.2.** The interface *shall* display number of users marking each object.
    * **1.3.6.3.** A user having marked an object as any of the above *shall* denote an association with the user and those objects. 

* **1.3.7.** There *should* be two ballots denoting "effort" and "rating" associated with every resource, topic, role or milestone. 


## 1.4. User Experience

* **1.4.1.** The interface *should* give its users notification messages through standard interfaces defined for each interface type.
    * **1.4.1.1.** If implemented, those notifications *shall* be given for scheduled resource milestones reminding the deadlines. 

* **1.4.2.** The users *should* be able to customize the way the notifications are sent. 

* **1.4.3.** The users *should* be able to search data assigned to topics using strings.

* **1.4.4.** The users *should* be able to access other users' profiles.
    * **1.4.4.1.** The Interface *should* display user's associations with topics, resources, milestones and roles including the type of association in the profile.

* **1.4.5.** The interface *should* be designed in accordance with the visual principles outlined in MIL-STD 1472H standard for human engineering.


# 2. Non-Functional Requirements

## 2.1. Availability
* **2.1.1.** An Android Application and a Web Application *shall* be implemented as instances of the Interface.
    * **2.1.1.1.** Android operating systems of version 10 and above *shall* be supported.

* **2.1.2.** The Interface *shall not* require any user to give text commands for any of its functionalities. It *shall* be possible to give all commands through the interface using a graphical interface.
    * *2.2.2.1.* Those commands *should* be either the standard input types provided by HTML 5 standard or those with equivalent functionality.

* **2.1.3.** The System *shall* express topics using semantic representation as defined in [Wikidata](https://www.wikidata.org/).
    * **2.1.3.1.** Topics *shall* be indexed using both the integer semantic ID as indexed in [Wikidata](https://www.wikidata.org/) in the Infrastructure.
    * **2.1.3.2.** The Interface *should* represent the topics as strings in the preferred language of the operating system of the user and a representation in whatever language is available if it is not available.
        * **2.1.3.2.1.** If the representation of the user's language is not found and there are multiple languages for which a representation is available, English *shall* be prioritized.

* **2.1.4.** The Web Application *should* only use standard HTML5 and Javacscript code that is compatible with Chromium and Firefox .

## 2.2. Performance
* **2.2.1.** The Infrastructure *shall* be able to support at least 100 user actions per second.

* **2.2.2.** The Infrastructure *shall* be able to support at least 10000 accounts.

* **2.2.3.** The Infrastructure *shall* have a response time of less than 1.0 second excluding network delay.

* **2.2.4.** The Infrastructure *shall* have an uptime of at least 99%.


## 2.3. Privacy

* **2.3.1.** The System *shall* be compliant with [GDPR](https://gdpr.eu/).
    * **2.3.1.1.** Users *shall* be given explicit and concise explanation of how their data may be used.
    * **3.2.1.2.** The interface *shall* give the users a means of approving that they understood how their data may be used at the time of account creation.
    * **3.2.1.3.** If any change of how data may be used, all users *shall* be given a notice and prohibited from using the System until they approve it.


* **2.3.2.** Users *shall* have authority over visibility by third entities of data related to their accounts. 
    * **2.3.2.1.** The interface *should* provide a simple page in which the users can select this.

## 2.4. Security

* **2.4.1.** Data that shall be reliably recorded in the Infrastructure *should* be recorded using a means of redundancy, such as using RAID.

* **2.4.2.** Application layer protocol used by The System *shall* be restricted to HTTPS.

