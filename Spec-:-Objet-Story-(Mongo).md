# Base de données : Stories

## Généralités
```
{
    "_id": objectId,
    "user_id": objectId,
    "character_name": string,
    "stage: int",
    "modules": [
        {
            "_id": objectId,
            "position": int
            "name": string,
            "components": array,
            "time_max": int,
            "win_condition": array,
            "response": {
                "success": string,
                "fail": string
            },
            "description": string,
            "_type": string
        }
    ],
    "components": array,
    "companion_name": string,
    "life": int
}
```
