# Overview
StudyLens integrates with [Learning Locker](https://www.ht2labs.com/learning-locker-community/overview/) to offer a xApi compliant learning record store (LRS). Arbitrary learning data from external sources can be directed at a Learning Locker instance which is paired with StudyLens. StudyLens will then interpret the statements and activities into the StudyLens platform.

# Learning Locker architecture
The Learning Locker system consists of 3 separate containers and a Mongo and a Redis instance.
* xApi
* api
* ui

## xApi
This is the xApi endpoint which is available to external sources to add learning statements to the LRS.

## api
This is backend API to manage Learning Locker. This is used by StudyLens to create new clients and stores which can be used.

## ui
This is the frontend web app of Learning Locker. This is used for administration and debugging purposes. This container should be disabled by default.

# Set up process
## Create admin user
To begin we have an admin user with a username and password

## api Login
To log into the api we must first receive a JWT token. To do this we make the following request
```
POST https://lrs/api/auth/jwt/password
Authorization: Basic AUTH_KEY
```
with `AUTH_KEY` being calculated as 
```python
b64encode(b"username:password").decode("ascii")
```
This gives us a JWT token which can be used in following api requests.

## Get Organisation id
You must have the id of the organisation this is possible through
```
GET https://localhost/api/v2/organisation
Authorization: Bearer JWT_TOKEN
```

## Create LRS
We must create a new store for the client to access
```
POST https://localhost/api/v2/lrs
Authorization: Bearer JWT_TOKEN
Content-Type: application/json

{
  "title": "LRS Title",
  "organisation": "1357924680acebdf1357924680acebdf"
}
```
This will return a JSON object with an id. This must be kept to attach the client in the following step.

## Create Client
To create a new client we use the following request
```
POST https://localhost/api/v2/client
Authorization: Bearer JWT_TOKEN
Content-Type: application/json

{
  "title": "New Title",
  "scopes": [
    "all",
    "xapi/all"
  ],
  "organisation": "1357924680acebdf1357924680acebdf",
  "lrs_id": "1234567890abcdeffedcba0987654321"
}
```
We should receive a response as
```json
{
  "api": {
    "basic_key": "fedcba0987654321fedcba0987654321",
    "basic_secret": "fedcba1234567890fedcba1234567890"
  },
  "authority": {
    "objectType": "Agent",
    "name": "New Client",
    "mbox": "mailto:hello@learninglocker.net"
  },
  "isTrusted": true,
  "scopes": [
    "all",
    "xapi/all"
  ],
  "_id": "1234567890abcdef1234567890abcdef",
  "organisation": "000111222333444555666abcdef",
  "updatedAt": "2019-11-28T13:44:54.258Z",
  "createdAt": "2019-11-28T13:44:54.258Z",
  "__v": 0,
  "id": "1234567890abcdef1234567890abcdef",
  "lrs_id": "1234567890abcdeffedcba0987654321"
}
```

## xAPI communication
Now that a client has been created we can use the `basic_key` and `basic_secret` values to interact with the xApi service. Similar to the api login we get the authorization token through
```python
b64encode(b"basic_key:basic_secret").decode("ascii")
```
Now we can insert a statement with the following request
```
POST https://localhost/data/xApi/statements
Authorization: AUTH_TOKEN
X-Experience-API-Version: API_VERSION
Content-Type: application/json

[{
  "actor": { "mbox": "mailto:test2@example.org" },
  "verb": { "id": "http://www.example.org/verb" },
  "object": { "id": "http://www.example.org/activity2" }
}]
```
