# Meeting 4.1

## Meeting Information 

### Date : 2021-04-13 21:00-22.30 (GMT+3)
### Platform : MS Teams

## Participants 

- [x] Alper Canberk Balcı
- [x] Bekir Tatar
- [ ] Egemen Kaplan
- [x] Emin Deniz
- [x] Eren Altunoğlu
- [x] Fikri Cem Yılmaz
- [x] Hatice Şule Erkul
- [x] Mehmet Yasin Şeremet
- [x] Selman Berk Özkurt

## Issues


## Decisions
We decided on key points about the architecture that the customer left to us. Now the system is logically organized as such:

-   Central elements in the system are the resources. 

-   The resources are added by users and will be made of small posts possibly including external links and task descriptions.

-   Every resource is going to be assigned a very specific semantic label.

-   Every resource is going to be its own thread similar to forum threads.

-   Every user will be able to mark every resource as "following", "done" or "hide from me".

-   Resources may have one or more prerequisites that must be declared done before declaring it done.

-   Users may rate resources using some number of stars.

-   The system is going to recommend users some resources depending on semantically analyzed topics he or she explored resources on, and those deemed similar to resources he or she rated highly using a black-box algorithm that is continuously improved.

-   Users are going to be assigned virtual trophy badges according to their interests, determination policy of those trophies will be a black box algorithm hidden from a user that may take into account how this person differs from other people's interests.

We are going to write our references considering roughly these scenarios:

-   An old computer scientist is pissed off by some people labeling an HTML exercise under programming. He wants to correct the classification.

-   A cheerful young person wants to find out about cooking creme caramel.

-   A person just heard about the website from a friend and wants to explore and maybe sign in to the service.

-   Some woman wants to clarify a point about a resource that she is an expert on. There are some others that do not share her opinion.

-   An astrologist who loves Google's "I am feeling lucky" button just finished some resources and wants to find out more.

## Achievements 

- [x] **Transfer the application comparison table** from Google Sheets to our wiki. To be done by *Emin* by 23.30 tonight.

- [x] ** Fikri will contact the customer about the customer meeting time.


## Assignments


## Next Meeting Info (Check Slack For Extraordinary Meeting With Customer)

### Date : 2021-04-18 13:30-15:00 (GMT+3)

### Platform : MS Teams
