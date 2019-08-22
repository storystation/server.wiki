## Action : Utilisateur clique sur "JOUER"

Serveur > Embed
  
### Vérification connexion Raspberry

**Oui** : Embed > Serveur

```
{
   "connexion_embed" : "OK"
}
```

_Led "globale" Raspberry s'allume_

**Non**

```
{
   "connexion_embed" : "KO"
}
```

_Demande d'intervention manuelle sur interrupteur_

### Vérification activation modules

A réfléchir...

### Aventure

Site > Serveur

**Lancement aventure**

Route game ?

### Modules

```
{
   module: {
      id: object id,
      
   }
}
```

## Routes

### POST /story

Request body: 

```json
{
    "story": {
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
}
```