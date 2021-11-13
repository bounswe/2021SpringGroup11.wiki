# Meeting 13.BE.2

## Meeting Information 

### Date : 2021-11-07 20:30-21:30 GMT+3
### Platform : Zoom

## Participants 

- [x] Eren Altunoğlu
- [x] Mehmet Yasin Şeremet
- [x] Selman Berk Özkurt

## Description

- Short-term update on the backend implementation progress

## Agenda

* Some questions about the implementation
* Additional endpoints
* Aftermath of the general meeting


## Discussion(Decisions)

* JWT structures and related application dependencies are discussed.
* Using heybooster library is found to be OK as it is open source and extremely short.
* Security drawbacks of SHA1 password hashing are considered.
* e-mail addresses are discussed. We will be using renaissancebounnoreply@gmail.com for authentication.
* We decided to store user photographs in the database in a rather efficient format as it seems to be a common practice.
* We decided not to use Swagger.

## Action Items 

* New updates on #125 subissues:
    * User registration and update endpoints will include a profile photo as a BASE64-encoded image file. #137 Deadline 15.11.2021
    * An endpoint for profile details will be implemented. #138 Deadline 15.11.2021
    * Deleted users' information will be kept in the database because their content will remain and will be labelled as belonging to a deleted user. #139 Deadline 15.11.2021
    * Search user endpoint will be created.#135 Deadline 15.11.2021
    * Forgot password endpoint will be implemented.#140 Deadline 15.11.2021
* API endpoint definitions will be written in [this page](https://github.com/bounswe/2021SpringGroup11/wiki/API-Endpoint-Definitions). #141 Deadline 15.11.2021
* Other implementation tasks remain the same. Deadline 15.11.2021
* Password hash function may be changed to a newer one #144 Deadline 15.11.2021

## Additional Notes

* Swagger will be researched by everyone to create documentation.
* First Milestone of the semester is near. From now on, we should work hard on implementation. 
* We will keep using branch 125 as it converged to the final output and only minor modifications are needed.

## Next Meeting Info


### Date : 2021-11-09 15:00-17:00 GMT+3


### Platform : Zoom
