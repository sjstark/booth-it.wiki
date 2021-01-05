The Booth It API is organized around REST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

**All API routes are to be prefixed with `/api` for distinction and clarity.**

Resources:
* [Users](#Users)
* [Shows](#Shows)
* [Booths](#Booths)
* [Events](#Events)

---

# Users
Endpoints for the `Users` resource:

* [Log In - `POST api/users/login`](#Log-In)
* [Sign Up - `POST api/users/signup`](#Sign-Up)
* [Log Out - `POST api/users/logout`](#Logout)


## Log In
Logs in an existing user
`POST api/users/login`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`email`| `string` | `email` of the user logging in | required |
|`password`| `string` | `password` of the user logging in | required |

### Returns
Upon success, logs in current user and responds with session id information. Upon failure, sends JSON error message (redacts parts of entry that are incorrect)

## Sign Up
Registers use in database
`POST api/users/signup`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`firstName`| `string` | `firstName` of the user logging in | required |
|`lastName`| `string` | `lastName` of the user logging in | required |
|`email`| `string` | `email` of the user logging in | required |
|`password`| `string` | `password` of the user logging in | required |
|`company`| `string` | `company` of the user logging in | required |
|`jobTitle`| `string` | `jobTitle` of the user logging in | required |
|`profilePic`| `image buffer` | `profilePic` of the user logging in |  |

### Returns
Upon success, registers current user and creates a database entry for user with information and `hashedPassword`. Responds with new `User` object. On failure, it responds with JSON response of incorrect or required fields.

## Logout
Logs user out from session
`POST api/users/logout`

### Body Parameters

_No Required Parameters_


### Returns
Logs user out by deleting the auth token from the session cookie. Redirects user to `/` front end route.

---

# Shows

Endpoints for the `Shows` resource:

* [Get All - `GET /shows`](#Get-All-Shows)
* [Get All Owned Shows - `GET /my-shows`](#Get-All-Owned-Shows)
* [Create New - `POST /shows`](#Create-New-Show)
* [Get Show by ID - `GET /shows/<hashedId>`](#Get-Show-by-ID)
* [Fully Update Show - `PUT /shows/<hashedId>`](#Fully-Update-Show)
* [Update Part of Show - `PATCH /shows/<hashedId>`](#Update-Part-of-Show)
* [Delete a Show - `DELETE /shows/<hashedId>`](#Delete-Show)
* [Add a Partner - `POST /shows/<hashedId>/partners`](#Add-a-Partner)
* [Remove a Partner - `DELETE /shows/<hashedId>/partners/<partnerId>`](#Remove-a-Partner)
* [Search - `GET /shows/search?includes={}&excludes={}`](#Search-Shows)

<!--
## Get All Shows
Receive all shows that are public

### Body Parameters

_No Required Parameters_

### Returns
Upon success, returns a JSON object with key `allShows`. `allShows` contains an array of [Show Objects](#Show-Object)

## Get All Owned Shows
Receive all shows that current logged in user is owner of

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`userId`| `integer` | `userId` of the user creating show | required, value taken from user's session |


### Returns
Upon success, returns a JSON object with key `allShows`. `allShows` contains an array of [Show Objects](#Show-Object)

## Create New Show
Creates a show for logged in user
`POST /shows`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the show created | required |
|`userId`| `integer` | `userId` of the user creating show | required, value taken from user's session |
|`isPrivate`| `boolean` | boolean representing whether or not to list the show on the "explore" page | required |
|`logo`| `image buffer` | image file for the logo of the show |  |

### Returns
Upon success, saves a show to the database and returns saved show as a [Show Object](#Show-Object)

## Get Show by ID
Retrieve a show by the showId
`GET /shows/<hashedId>`

### Body Parameters

_No Required Parameters_

### Returns
Upon success, returns the found show as a [Show Object](#Show-Object)

## Fully Update Show
Updates every property of a show
`PUT /shows/<hashedId>`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the show created | required |
|`userId`| `integer` | `userId` of the user creating show | required, value taken from user's session |
|`isPrivate`| `boolean` | boolean representing whether or not to list the show on the "explore" page | required |
|`logo`| `image buffer` | image file for the logo of the show |  |

### Returns
Upon success, updates the given show and returns saved show as a [Show Object](#Show-Object)

## Update Part of Show
Updates a single field of Show
`PATCH /shows/<hashedId>`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`userId`| `integer` | `userId` of the user creating show | required, value taken from user's session |
|`<field>`| `<>` | applicable field of Show object to update | required |


### Returns
Upon success, updates the given show and returns saved show as a [Show Object](#Show-Object)

## Delete Show
Delete a show with a provided id
`DELETE /shows/<hashedId>`

### Body Parameters

_No Required Parameters_


### Returns
Deletes the provided show as well as _ALL_ booths associated to show. Sends error if fails. -->

---

# Booths

Endpoints for the `Booths` resource:

* [Get All - `GET /show/<hashedId>/booths`](#Get-All-Booths)
* [Create New - `POST /booths`](#Create-New-Booth)
* [Get Booth by ID - `GET /booths/<hashedId>`](#Get-Booth-by-ID)
* [Fully Update Booth - `PUT /booths/<hashedId>`](#Fully-Update-Booth)
* [Update Part of Booth - `PATCH /booths/<hashedId>`](#Updated-One-Property-of-a-Booth)
* [Delete a Booth - `DELETE /booths/<hashedId>`](#Delete-Booth)
* [Search - `GET /booths/search?includes={}&excludes={}`](#Search)

<!-- ## Get All Booths
Gets a show of all booths the logged in user has access to
`GET /booths`

### Body Parameters

_No Required Parameters_

### Returns
Upon success, returns a JSON object with key `allBooths`. `allBooths` contains an array of [Booth Objects](#Booth-Object)

## Create New Booth
Creates a booth for logged in user
`POST /booths`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the booth created | required |
|`showId`| `integer` | `showId` of the show the booth belongs to |  |
|`estimate`| `integer` | `estimate` of time required to complete booth |  |
|`dueDate`| `datetime` | `dueDate` for the booth completion |  |
|`createdBy`| `integer` | `userId` of the user creating booth | required, value taken from user's session |

### Returns
Upon success, saves a booth to the database and returns saved booth as a [Booth Object](#Booth-Object)

## Get Booth by ID
Retrieve a booth by the boothId
`GET /booths/<hashedId>`

### Body Parameters

_No Required Parameters_

### Returns
Upon success, returns the found booth as a [Booth Object](#Booth-Object)

## Fully Update Booth
Updates every property of a booth
`PUT /booths/<hashedId>`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the booth created | required |
|`showId`| `integer` | `showId` of the show the booth belongs to |  |
|`estimate`| `integer` | `estimate` of time required to complete booth |  |
|`dueDate`| `datetime` | `dueDate` for the booth completion |  |
|`createdBy`| `integer` | `userId` of the user creating booth | required, value taken from user's session |

### Returns
Upon success, updates the given booth and returns saved booth as a [Booth Object](#Booth-Object)

## Update One Property of a Booth
Updates a single property of a booth
`PATCH /booths/<hashedId>`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the booth created |  |
|`showId`| `integer` | `showId` of the show the booth belongs to |  |
|`estimate`| `integer` | `estimate` of time required to complete booth |  |
|`dueDate`| `datetime` | `dueDate` for the booth completion |  |
|`createdBy`| `integer` | `userId` of the user creating booth | required, value taken from user's session |

### Returns
Upon success, updates only the properties provided for a given booth and returns saved booth as a [Booth Object](#Booth-Object)

## Delete Booth
Delete a booth with a provided id
`DELETE /booths/<hashedId>`

### Body Parameters

_No Required Parameters_


### Returns
Deletes the provided booth. Sends error if fails.

## Search
Search for booths with given parameters
`GET /booths/search?includes={}&excludes={}`

### Body Parameters

_No Required Parameters on body_
`includes` in query is an URI encoded string of search terms to exclude
`excludes` in query is an URI encoded string of search terms to exclude


### Returns
Upon success, returns a JSON object with key `allBooths`. `allBooths` contains an array of [Booth Objects](#Booth-Object)

---

# Stats

Endpoints for the `Stats` resource:

* [Number of Booths Created - `GET /stats/booths-created`](#Number-of-Booths-Created)

## Number of Booths Created
Get the number of booths created by Never Forget
`GET /stats/booths-created`

### Body Parameters

_No Required Parameters_


### Returns
Returns a [JSON object with properties for shields.io formatting](#Booths-Created-Object) -->


---
# Objects

## User Object
```json
{
  "hashedId": "3gS1fXXFp1",
  "firstName": "Derrick",
  "lastName": "Davis",
  "email": "derrick@fb.com",
  "company": "Facebook Video Analytics",
  "job": "External Partnership Manager",
  "card": {BusinessCardJSONObject}
}
```

## Show Object
```json
{
  "hashedId": "3gS1fXXFp1",
  "title": "International Broadcaster's Convention",
  "description": "IBC is the largest convention in the world for the film and media industry.",
  "dates": ["12-21-2020", "12-22-2020", "12-24-2020"],
  "primaryColor": "#23A3B3",
  "secondaryColor": "#A333F3"
}
```

## Booth Object
```json
{
  "hashedId": "xIgNxplT6b",
  "hashedShowId": "3gS1fXXFp1",
  "company": "Facebook",
  "description": "Facebook's video and marketting services can help serve metrics and analytics for your next project!",
  "primaryColor": "#4267B2",
  "secondaryColor": "#898F9C",
  "size": "Large",
  "profile": {ProfilePageJSONObject}
}
```
