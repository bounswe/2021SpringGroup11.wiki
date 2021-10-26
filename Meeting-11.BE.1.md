# Meeting 

## Meeting Information 

### Date : 2021-10-23 20:15 GMT+3
### Platform : Zoom

## Participants 

- [x] Eren Altunoğlu
- [x] Mehmet Yasin Şeremet
- [x] Selman Berk Özkurt
*Guest:* Hazar Çakır


## Issues

* Decide on the backend framework we will use in our project
* Decide on the database we will use in our project
* Class diagram revision & update

## Decisions

* We decided to use Flask framework for our endpoints.
    * Yasin made a presentation about Spring framework.
    * Eren gave a short example for Flask. Everyone had previous experience with Flask. 
    * Django was ruled out from beginning due to its unnecessarily high complexity.

* We decided to use MongoDB as our database management system.
    * We are planning to make effective use of nested structures in JSON.

* We decided to set up two MongoDB databases.
    * One database is going to store information depicted in the Class Diagram as the User.
    * One database is going to store the same for Resource and its inheriting classes.
    * These databases are going to be managed by the same DBMS server on the same machine. All endpoints are going to use those.

* (Prone to change) All Flask processes and the database are going to be containerized separately to allow parallel workflow.


## Achievements 

* Class diagram updated in accordance with the latest modifications in the mock-ups and requirements.
* Outline of the backend architecture is decided upon.

## Action Items

* The latest version of the class diagram will be uploaded to group wiki page by Yasin. --- Deadline: 26.10.2021
* Create MongoDB Atlas connection and share with the rest of the team by Eren. --- 30.10.2021
* Create database schema by Selman. --- 30.10.2021 OR the next backend meeting

## Next Meeting Info

* In the next meeting the first api will be created and tested together.

* **Time/Platform TBD** in the group meeting 2021-10-26.
