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
            "type": string
        }
    ],
    "components": array,
    "companion_name": string,
    "life": int
}
```

## Exemple
```
{
    "id": objectId("507f1f77bcf86cd799439011"),
    "user_id": objectId("459e2a77bce48cd458231675"),
    "character_name": "Marty",
    "stage": 0,
    "modules": [
        {
            "_id": ObjectId("a59d47fe45a789d79ab39a78"),
            "position": 0,
            "name": "Mélange de couleurs",
            "components": [
                "button"
            ],
            "time_max": 100,
            "win_condition": "cyan",
            "module_response": {
                "Success": "Tu appuyes sur les boutons. Une fraction de seconde après, tu entends la porte se dévérouiller. Parfait, tu vas pouvoir continuer!",
                "Fail": "Tu appuyes sur les boutons, et attends quelques seconde. Rien ne se passe. Malheureusment, l'écran s'est éteint, et tu ne peux malheureusement pas essayer un autre code. Tu fais demi-tour, en espérant trouver une autre piste..."
            },
            "description": "Tu arrives dans un pièce vide. Vide ? Non ! Sur le mur opposé, une porte, apparemment fermée. Lorsque tu t'en approche, une petit écran s'allume. Rien de particulier, si ce n'ai qu'il est coloré. Peut-être qu'en retrouvant cette couleur à l'aide de ton boitier, ça ouvrira la porte?",
            "type": "colors"
        }
    ],
    "components": [
        "diode",
        "button",
        "distance sensor"
    ],
    "companion_name": "Einstein",
    "life": 3
}
```