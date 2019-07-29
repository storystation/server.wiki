## DTO logon

### Input

```json
{
    "login": "string",
    "password": "string"
}
```

### Responses

200:

```json
{
    "token": "string",
    "expires": "int"
}
```

400, 403:

`empty`

## DTO register

### Input

```json
{
    "username": "string",
    "email": "email",
    "password": "string"
}
```

### Response

201:

```json
{
    "token": "string",
    "expires": "int"
}
```

400:

```json
{
    "error": "string"
}
```

## Méthode d'authentification

