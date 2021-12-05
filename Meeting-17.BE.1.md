# Meeting 17.BE.1

## Meeting Information 

### Date : 2021-12-05 19:30-21:00 GMT+3
### Platform : Zoom

## Participants 

- [x] Eren Altunoğlu
- [x] Mehmet Yasin Şeremet
- [x] Selman Berk Özkurt

## Description

- Planning for Milestone 2 objectives 
- Discussion on the endpoint definitions decided with the rest of the team.
- Discussion on the latest version of the project plan if it is uploaded this time.

## Agenda

* Deciding on the new collections' structures in the database


## Discussion(Decisions)
* Following relations will be kept in separate collections for topics, resources and users with the format: `_id, follower_id, followed_id, createdAt`
* We checked out the Wikidata and its API. Among many alternative routes we tested, we decided to use the REST API at https://www.mediawiki.org/wiki/API:Pageprops
* We implemented the basis for the upcoming endpoints during the meeting as the branch 205


## Action Items 
_migrated from previous meeting_
* The model of path will be created. Deadline 12.12.2021
* The model of comment will be created. Deadline 12.12.2021
* Create Path endpoint will be implemented. Deadline 12.12.2021
* Enroll for Path endpoint will be implemented. Deadline 12.12.2021
* Rate Path endpoint will be implemented. Deadline 12.12.2021
* Give an effort for path endpoint will be implemented. Deadline 12.12.2021
* Search with Topics endpoint will be implemented. Deadline 12.12.2021
* Search of Paths endpoint will be implemented. Deadline 12.12.2021
* Favorite Topic endpoint will be implemented. Deadline 12.12.2021
* Follow/Unfollow User endpoint will be implemented. Deadline 12.12.2021
* Wikidata API requests will be researched. Deadline 10.12.2021

## Additional Notes
* We should discuss with the frontend which data from the Wikidate they want to pull themselves, and which we should redirect them. We are currently assuming that all interactions with Wikidata will be handled by backend.


## Next Meeting Info

### Date : Will be decided after team meeting. 

### Platform : Zoom
