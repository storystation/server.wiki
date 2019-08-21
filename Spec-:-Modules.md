# Base de données : Modules

## Généralités
```
{
    "id": objectId,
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
```

## Exemple
```
{
    "id": objectId("507f1f77bcf86cd799439011"),
    "name": "Mélange de couleurs",
    "components": 
        [
            "diode", 
            "button"
        ],
    "time_max": 6,
    "win_condition":
        [
            "blue",
            "green",
            "red",
            "magenta",
            "yellow",
            "cyan",
            "white"
        ],
    "response": {
        True: "Tu appuyes sur les boutons. Une fraction de seconde après, tu entends la porte se dévérouiller. Parfait, tu vas pouvoir continuer!",
        False: "Tu appuyes sur les boutons, et attends quelques seconde. Rien ne se passe. Malheureusment, l'écran s'est éteint, et tu ne peux malheureusement pas essayer un autre code. Tu fais demi-tour, en espérant trouver une autre piste..."
    },
    "description": "Tu arrives dans un pièce vide. Vide ? Non ! Sur le mur opposé, une porte, apparemment fermée. Lorsque tu t'en approche, une petit écran s'allume. Rien de particulier, si ce n'ai qu'il est coloré. Peut-être qu'en retrouvant cette couleur à l'aide de ton boitier, ça ouvrira la porte?",
    "type": "colors"
}
```

## Réponse de la board
```
{
  "module_id": ObjectId(),
  "result": string ("OK" || "KO")
}
```