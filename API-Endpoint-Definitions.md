# API Documentation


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


# Admin (`admin/`)

_This interface is automatically generated by Django. It is not related to the admin role as defined in the design documents._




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