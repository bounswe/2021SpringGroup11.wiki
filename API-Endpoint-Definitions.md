
# API Documentation

### Link (http://35.209.23.51/)

# Authentication (`authentication/`)


## Sign up (`authentication/signup/`) (`POST`)
### Request Data Fields
* `username`: Username for the user
* `email`: E-mail address to be used later
* `password`: Password to be used for authentication
* `firstname`: Given name of the user
* `lastname`: Surname of the user
* `bio`(optional): A description to be displayed in the user's profile page
* `photo`(optional): BASE64-encoded image file to be used as the profile picure of the user


### Response Data Fields
* `detail`: A string equal to `USER_CREATED` denoting success of the operation.


### Authorization Level: None


### Example
**Request:**
```

```
**Response:**
```
{
    "detail":"USER_CREATED"
}
```

## Login (`authentication/login/`) (`POST`)
### Request Data Fields
* `username`: Username of the user.
* `password`: Password of the user.


### Response
A JWT token (as a string, not JSON) is returned. 

### Authorization Level: None


### Example
**Request:**
```
{
    "username": "Eren",
    "password": "asd1234"
}
```
**Response:**
```
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VybmFtZSI6IkVyZW4iLCJlbWFpbCI6ImVyZW5hbHR1bm9nbHVAZ21haWwuY29tIiwiaXNBZG1pbiI6ZmFsc2UsImV4cCI6MTYzNjgzMTgwOX0.KWv65CJdQ5pp5SsyMCPGabx3TakKKmpBH9PJyZqHd6k
```

## Refresh Token (`authentication/refresh-token/`) (`POST`)
### Request Data Fields
* ``: 

### Response Data Fields
* ``:

### Authorization Level: _Logged in User_

JWT in `auth` section of the header required. See "Login" for details.


### Example
**Request:**
```

```
**Response:**
```

```

## Forgot Password (`authentication/forgot-password/`) (`POST`)
### Request Data Fields
* `username`: Username of the user.

### Response Data Fields
* `detail`: Response message.

### Authorization Level: _None_


### Example
**Request:**
```
{
    "username": "Eren"
}
```
**Response:**
```
{
    "detail": "EMAIL_SENT"
}
```



# User (`user/`)

## Edit User (`user/edit-user/`) (`POST`)
### Request Data Fields
* `firstname`(optional): First name of the user to be displayed.
* `lastname`(optional): Surname of the user to be displayed.
* `isDeleted`(optional): Boolean. Equivalent to using "Delete" endpoint.
* `bio`(optional): Text to be displayed in the user's profile page.
* `photo`(optional): BASE64-encoded image file. Is set as the profile picture of the user.


### Response Data Fields
* `username`: Username of the user.
* `email`: Email of the user.
* `firstname`: First name of the user.
* `lastname`: Surname of the user.
* `isAdmin`: Boolean. Admin status of the user.
* `isBanned`: Boolean. Ban status of the user.
* `createdAt`: Create date of the user profile.
* `updatedAt`: Update date of the user profile.
* `lastLogin`: Last login date of the user profile.
* `finishedResourceCount`: Count of finished resources by the user.
* `isVerified`: Boolean. Profile verification status.
* `bio`: Text to be displayed in the user's profile page.
* `photo`: BASE64-encoded image file of the profile picture.


### Authorization Level: _Logged in User_

JWT in `auth` section of the header required. See "Login" and "Refresh Token" for details.

Users can access the endpoint for only their `username`s in the JWT token.


### Example
**Request:**
```
{
    "lastname": "Seremet",
    "bio": "I'm a computer engineering student."
}
```
**Response:**
```
{
    "username": "YasinDeneme1",
    "email": "yasindeneme1@gmail.com",
    "firstname": "yasin",
    "lastname": "Seremet",
    "isAdmin": false,
    "isBanned": false,
    "createdAt": 1636189688,
    "updatedAt": 1636189688,
    "lastLogin": 1636833653,
    "finishedResourceCount": 0,
    "isVerified": false,
    "bio": "I'm a computer engineering student.",
    "rememberMe": true
}
```


## Search User (`user/search-user/<search_text>`) (`GET`)
### Request Data Fields

_None_

Last portion of the URI is the query text.


### Response Data Fields
Response data is a JSON list of `username` fields.

### Authorization Level: _None_


### Example

**Request:**
```

```

**Response:**
```

```


## Ban User (`user/ban-user/`) (`POST`)

### Request Data Fields
* `username`: Username of the user.
### Response Data Fields
* `detail`: Response message.
### Authorization Level: _Logged in Admin_

JWT in `auth` section of the header required. See "Login" and "Refresh Token" for details.


### Example
**Request:**
```
{
    "username": "Eren"
}
```

**Response:**
```
{
		"detail": "User with username: Eren banned successfully"
}
```


## Get Profile (`user/get-profile/<username>`) (`GET`)
### Request Data Fields
_None_
`username` is the last field in the URI


### Response Data Fields
* `username`: Username of the user.
* `email`: Email of the user.
* `firstname`: First name of the user.
* `lastname`: Surname of the user.
* `isAdmin`: Boolean. Admin status of the user.
* `isBanned`: Boolean. Ban status of the user.
* `createdAt`: Create date of the user profile.
* `finishedResourceCount`: Count of finished resources by the user.
* `isVerified`: Boolean. Profile verification status.
* `bio`: Text to be displayed in the user's profile page.


### Authorization Level: _None_


### Example
**Request:**
```

```
**Response:**
```
{
    "username": "Eren",
    "email": "erenaltunoglu@gmail.com",
    "firstname": "Eren",
    "lastname": "Altunoglu",
    "isAdmin": false,
    "isBanned": false,
    "createdAt": 1636469244,
    "finishedResourceCount": 7,
    "isVerified": false,
    "bio": "You know who I am"
}
```

## Change Password (`user/change-password/`) (`POST`)
### Request Data Fields
* `password`: the new password specified by user

### Response Data Fields
* `username`: Username of the user.
* `email`: Email of the user.
* `firstname`: First name of the user.
* `lastname`: Surname of the user.
* `isAdmin`: Boolean. Admin status of the user.
* `isBanned`: Boolean. Ban status of the user.
* `createdAt`: Create date of the user profile.
* `updatedAt`: Update date of the user profile.
* `lastLogin`: Last login date of the user profile.
* `finishedResourceCount`: Count of finished resources by the user.
* `isVerified`: Boolean. Profile verification status.
* `bio`: Text to be displayed in the user's profile page.

### Authorization Level:
JWT in `auth` section of the header required. See "Login" for details.

### Example
**Request:**
```
{
    "password": "123456"
}
```
**Response:**
```
{
    "username": "Eren",
    "email": "erenaltunoglu@gmail.com",
    "firstname": "Eren",
    "lastname": "Altunoglu",
    "isAdmin": false,
    "isBanned": false,
    "createdAt": 1636469244,
    "updatedAt": 1636469244,
    "lastLogin": 1636827704,
    "finishedResourceCount": 0,
    "isVerified": false,
    "bio": "You know who I am",
    "rememberMe": true
}
```

## Get Follower and Followed Users(`user/get-follow/`) (`GET`)
### Request Data Fields
* `username`: Username for the user

### Response Data Fields
* `followers`: A list of usernames
* `followed`: A list of usernames


### Authorization Level: _Logged in User_


## Follow User(`user/follow-user/`) (`POST`)
### Request Data Fields
* `username`: Username for the user

### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation. `ALREADY_FOLLOWED` on already existing relation.


### Authorization Level: _Logged in User_


## Unfollow User(`user/unfollow-user/`) (`POST`)
### Request Data Fields
* `username`: Username for the user

### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation. `NOT_FOLLOWED` on already existing relation.


### Authorization Level: _Logged in User_


## User Wordcloud(`user/wordcloud/`) (`POST`)

### Request Data Fields
* `width`: (_optional_) integer width in pixels of the image requested
* `height`: (_optional_) integer height in pixels of the image requested
* `user`: string of the username to generate the wordcloud about

### Response
A string that contains a BASE64-encoded PNG file.


### Authorization Level: _Logged in User_


## Global Activity Streams(`user/global-activity-streams/`) (`POST`)

### Request Data Fields
* no data requested

### Response
* `streams`: List of activity streams 

### Authorization Level: _Logged in User_


##  Activity Streams(`user/global-activity-streams/`) (`POST`)

### Request Data Fields
* `username`: Username of the user

### Response
* `streams`: List of activity streams 

### Authorization Level: _Logged in User_


# Admin (`admin/`)

_This interface is automatically generated by Django. It is not related to the admin role as defined in the design documents._


# Path (`path/`)


## Create Path (`path/create-path/`) (`POST`)
### Request Data Fields
* `title`: Title of the path
* `description`: Description of the path
* `topics`: Related topics of the path
* `creator_username`: Username of the path creator
* `creator_email`: Email of the path creator
* `created_at`: The time the path is created
* `photo`: Photo of the path
* `milestones`: List of milestones related to the path
* `is_banned`: Boolean. The condition indicates the path whether it is banned or not.
* `is_deleted`: Boolean. The condition indicates the path whether it is deleted or not.

### Response Data Fields
* `pathID`: ID of the created path.


### Authorization Level: _Logged in User_

## Edit Path(`path/edit-path/`) (`POST`)
### Request Data Fields
* `path_id`: ID of the path
* `title`: Title of the path
* `description`: Description of the path
* `topics`: Related topics of the path
* `photo`: Photo of the path
* `milestones`: List of milestones related to the path
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation


### Authorization Level: _Logged in User_

## Finish Milestone (`path/finish-milestone/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `milestone_id`: ID of the milestone
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation


### Authorization Level: _Logged in User_

## Unfinish Milestone (`path/unfinish-milestone/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `milestone_id`: ID of the milestone
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation


### Authorization Level: _Logged in User_

## Rate Path (`path/rate-path/`) (`POST`)
### Request Data Fields
* `rating`: Point given as rating
* `path_id`: ID of the path
* `username`: Username of the user
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation.


### Authorization Level: _Logged in User_

## Effort Path (`path/effort-path/`) (`POST`)
### Request Data Fields
* `effort`: Point given as effort
* `path_id`: ID of the path
* `username`: Username of the user
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation.


### Authorization Level: _Logged in User_

## Enroll Path(`path/enroll-path/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `target`: ID of the path
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation. `ALREADY_ENROLLED` on already existing relation.


### Authorization Level: _Logged in User_

## Unenroll Path(`path/unenroll-path/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `target`: ID of the path
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation. `NOT_ENROLLED` on already existing relation.


### Authorization Level: _Logged in User_

## Get Enrolled Paths(`path/get-enrolled-paths/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
### Response Data Fields
* `allPaths`: A list consisting of paths, each path has its `path_id`, `rating`, `effort`, `isFollowed` data.


### Authorization Level: _Logged in User_

## Follow Path(`path/follow-path/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `target`: ID of the path
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation. `ALREADY_FOLLOWED` on already existing relation.


### Authorization Level: _Logged in User_

## Unenroll Path(`path/unfollow-path/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `target`: ID of the path
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation. `NOT_FOLLOWED` on already existing relation.


### Authorization Level: _Logged in User_

## Get Followed Paths(`path/get-followed-paths/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
### Response Data Fields
* `allPaths`: A list consisting of paths, each path has its `path_id`, `rating`, `effort`, `isFollowed` data.


### Authorization Level: _Logged in User_

## Finish Path(`path/finish-path/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `path_id`: ID of the path
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation.


### Authorization Level: _Logged in User_

## Get Path(`path/get-path/<path_id>/`) (`GET`)
### Request Data Fields
* `username`: Username of the user
### Response Data Fields
* `path`: Path with its data and all its milestones including `_id`, `title`, `body`, `isFinished`, `milestones`, `topics`.


### Authorization Level: _Logged in User_

## Get Related Path(`path/related-path/<topic_id>/`) (`GET`)
### Request Data Fields
* `username`: Username of the user
### Response Data Fields
* `paths`: A list consisting of paths, each path has its `path_id`, `rating`, `effort`, `isFollowed`, `isEnrolled` data.


### Authorization Level: _Logged in User_


## Search Path(`path/search-path/<search_text>/`) (`GET`)
### Request Data Fields
* `username`: Username of the user
### Response Data Fields
* `paths`: A list consisting of paths, each path has its `path_id`, `rating`, `effort`, `isFollowed`, `isEnrolled` data.


### Authorization Level: _Logged in User_

## My Paths(`path/my-paths/`) (`GET`)
### Request Data Fields
* `username`: Username of the user
### Response Data Fields
* `paths`: A list consisting of paths, each path has its `path_id`, `rating`, `effort` data.


### Authorization Level: _Logged in User_


## Path Wordcloud(`path/wordcloud/`) (`POST`)

### Request Data Fields
* `width`: (_optional_) integer width in pixels of the image requested
* `height`: (_optional_) integer height in pixels of the image requested
* `path_id`: string key of the path to generate the wordcloud for

### Response
A string that contains a BASE64-encoded PNG file.

### Authorization Level: _Logged in User_


## Finish Task(`path/finish-task/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `milestone_id`: id of milestone
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation

### Authorization Level: _Logged in User_


## Unfinish Task(`path/unfinish-task/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `milestone_id`: id of milestone

### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation

### Authorization Level: _Logged in User_


## Add Resource(`path/add-resource/`) (`POST`)
### Request Data Fields
* `username`: Username of the user
* `path_id`: id of path
* `order`: number of order
* `link`: a URL link directing the resource
* `description`: explanation about the resource

### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation

### Authorization Level: _Logged in User_


## Get Popular(`path/popular/`) (`GET`)
### Request Data Fields
* `username`: Username of the user

### Response Data Fields
* `topics`: List of popular topics
* `paths`: List of popular paths

### Authorization Level: _Logged in User_


## Get New(`path/new/`) (`GET`)
### Request Data Fields
* `username`: Username of the user

### Response Data Fields
* `topics`: List of new topics
* `paths`: List of new paths

### Authorization Level: _Logged in User_


## Get For You(`path/foryou/`) (`GET`)
### Request Data Fields
* `username`: Username of the user

### Response Data Fields
* `topics`: List of topics suggested for given user
* `paths`: List of paths suggested for given user

### Authorization Level: _Logged in User_


# Topic (`topic/`)


## Favorite Topic (`topic/favorite-topic/`) (`POST`)
### Request Data Fields
* `target`: ID of the topic
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation. `ALREADY_FAVORITE` on already existing relation.


### Authorization Level: _Logged in User_

## Unfavorite Topic (`topic/unfavorite-topic/`) (`POST`)
### Request Data Fields
* `target`: ID of the topic
### Response Data Fields
* `detail`: A string equal to `SUCCESSFUL` denoting success of the operation. `NOT_FAVORITE` on already non-existing relation.


### Authorization Level: _Logged in User_

## Search Topics (`topic/search-topic/<search_text>/`) (`GET`)
### Request Data Fields
### Response Data Fields
* A list of topic objects. A topic object will include `name`, `ID`, `description` and `isFav` fields.

### Authorization Level: _Logged in User_

## Get Topic (`topic/get-topic/<topic_id>/`) (`GET`)
### Request Data Fields
### Response Data Fields
* A list of topic objects. A topic object will include `name`, `ID`, `description` and `isFav` fields.

### Authorization Level: _Logged in User_

## Related Topics (`topic/related-topic/<topic_id>/`) (`GET`)
### Request Data Fields
### Response Data Fields
* A list of topic objects. A topic object will include `name`, `ID` and `isFav` fields.

### Authorization Level: _Logged in User_

## MY Topics (`topic/my-topic/`) (`GET`)
### Request Data Fields
### Response Data Fields
* A list of topic objects. A topic object will include `name`, `ID`, `description` and `isFav` fields.

### Authorization Level: _Logged in User_