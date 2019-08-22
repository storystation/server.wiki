_Prefix_: /auth/

@auth routes:

- logon
- details

@auth header:

`Authorization: Bearer <jwt>`

### POST /auth/register

Creates a new user

**Rules**:

- username and email are UNIQUE in the database
- email must comply to _email address rules_.
- all fields are required

**Input**: 

```json
{
    "username": "string",
    "email": "email",
    "password": "string"
}
```

**Response**: 

**201**:

```json
{
    "created_at": "IsoDate",
    "email": "string",
    "id": "5d5d5a0df4e0d79e0485bb58",
    "tokens": [ "string" ],
    "username": "string"
}
```

**400**:

```json
{
    "error": "string",
    "message": "string"
}
```

### POST /auth/logon

Logs an user with its credentials

Rules:

- login can be the user's username or email
- all fields are required

**Input**: 

```json
{
    "login": "string",
    "password": "string"
}
```

**Response**:

**200**:

```json
{
    "token": "string"
}
```

**400**: Empty

**403**:

```json
{
    "error": "Login or password is incorrect"
}
```

## GET /auth/details

Returns the user document related to the token in Authorization header

**Response**:

**200**:

```json
{
    "username" : "",
    "email": "",
    "id": "",
    "created_at": "YYYY-MM-DDTHH:MM:SS.mmmmmmZ"
}
```

**401**:

```json
unauthenticated
``` 

## GET /auth/logout

Logs the user out by wiping its token away from the DB

```json
{
    "username" : "",
    "email": "",
    "id": "",
    "created_at": "YYYY-MM-DDTHH:MM:SS.mmmmmmZ"
}
```

*Response*:

204: No content

**401**:

```json
unauthenticated
``` 