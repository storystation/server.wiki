## POST /story

Request body: 

> Ce qu'on récupère aussi côté application

```json
{
    "_id": "",
    "user_id": 0,
    "character_name": "",
    "module": [
        {
            "_id": "",
            "position": 0,
            "name": "",
            "components": "",
            "time_max": 0,
            "win_condition": "",
            "answers": [
                {
                    "text": "",
                    "destination": 0
                }
            ],
            "response": {
                "success": "",
                "fail": ""
            },
            "description": "",
            "type": ""
        }
    ],
    "components": [
        ""
    ],
    "companion_name": "string",
    "life": 0
}
```

Response:

- 201: `new objet id`
- 400: Bad request
- 401: Unauthorized
