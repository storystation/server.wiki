## Doc API

### POST /auth/register

Input: 

```json
{
    "username": "string",
    "email": "email",
    "password": "string"
}
```

Response: 

201:

```json
{
    "created_at": "IsoDate",
    "email": "string",
    "id": "5d5d5a0df4e0d79e0485bb58",
    "tokens": [ "string" ],
    "username": "string"
}
```

400:

```json
{
    "error": "string",
    "message": "string"
}
```

### POST /auth/logon

Input: 

```json
{
    "login": "string",
    "password": "string"
}
```

Response:

200:

```json
{
    "token": "string"
}
```

400, 403:

`empty`

## Méthode d'authentification

