# Structure
This Program's API is vaguely inspired by REST, and while not strictly adhering to it's core concepts, i tried to keep the general structure of the API as RESTful as possible, without compromising core functionality.

## Data types
**ID** = string: An 8 character string, which is a base64 encoded integer. used to address resources in the API.

**Date** = string: A ISO 8601 encoded string

**Token** = string: A UUID in string format as per RFC 9562. either hyphenated or not. 

## Authentication
MCManager utilizes bearer token authentication. It can be provided either through a cookie (`session-token=TOKEN`) or through a header (`Authorization: Bearer TOKEN`). To see how to obtain a session token look at `POST /api/session`

# Routes
Currently there are two main types of routes. Session routes, with everything connected with user's session takes place, and object routes, which is almost everything else.

## User Routes
### `GET /api/session (NOT IMPLEMENTED)`
-----
`200 OK`

returns the current session the user is authenticated with 
```
{
  id: string // the session's ID
  user_id: string // authenticated user's id
  created: string // the Date of creation
  expires: boolean // whether the session expires or not 
}
```
example
```
{
  "id": "7lt1A2Iy",
  "user_id": "1TJdB_y4",
  "created": "2025-07-02T09:46:59.290250594Z",
  "expires": true
}
```
-----
`401 UNAUTHORIZED`

returns whether the user's session token is invalid, missing, the session is expired or the user is disabled

the response has an empty body

### `POST /api/session`
**POST data**:

```
{
  username: string // user's username
  password: string // user's password
}
```
example
```
{
  "username": "Joe",
  "password": "Password123"
}
```
-----
`201 CREATED`

returns the **session token** of a new session of the user.
```
{
  token: Token // see Structure > Data types
}
```
example
```
{
  "token": "23494da474b34c4f97066725ea34526d"
}
```
-----
`401 UNAUTHORIZED`

returns when the authentication fails for any reason, be it a non-existent user or an invalid password

the response has an empty body

### `GET /api/session/user`
-----
`200 OK`

returns the authenticated user
```
{
  id: ID
  username: string // user's username
  group_id: ID // of the group user belongs to (see /api/groups), which dictates their permissions
  total_memory_usage: integer // a value used to reduce backend queries. it is the cumulative amount of memory used by all of user's enabled worlds (see /api/groups for restrictions on that value)
  enabled: boolean // whether the user can use the API
}
```
example
```
{
  "id": "1TJdB_y4",
  "username": "Joe",
  "group_id": "18IOU9A8",
  "total_memory_usage": 1024,
  "enabled": true
}
```

-----
`401 UNAUTHORIZED`

same as `GET /api/session:401`

### `POST /api/session/user`
**POST data**:
```
{
  username: string // user's username
  password: string // user's password
}
```
example
```
{
  "username": "Joe",
  "password": "Password123"
}
```
**Query parameters**:
```
  token: Token // needed only if a server requires an invite to create account (see GET /api/server), the invite token should be provided as a query parameter
```
example
```
POST /api/session/user?token=8d5819f3063b4415a6393e95526cde6b
```
-----
`200 OK`

returns the created user. usually after creating the user another request should be made to `POST /api/session` in order to optain a session token
```
{
  id: ID
  username: string // user's username
  group_id: ID // of the group user belongs to (see /api/groups), which dictates their permissions
  total_memory_usage: integer // a value used to reduce backend queries. it is the cumulative amount of memory used by all of user's enabled worlds (see /api/groups for restrictions on that value)
  enabled: boolean // whether the user can use the API
}
```
example
```
{
  "id": "1TJdB_y4",
  "username": "Joe",
  "group_id": "18IOU9A8",
  "total_memory_usage": 0,
  "enabled": true
}
```
-----
`400 BAD_REQUEST`

returns if either the username or password do not follow the spec*

*the spec does not exist

-----
`401 UNAUTHORIZED`

returns when the server requires an invite token, but it was not provided or was invalid

-----
`409 CONFLICT`

returns when the username is already taken by another user (avoid this by querying `GET /api/valid/username/USERNAME`)

