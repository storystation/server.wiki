## Site

Sending message, available types:

- init_module
- timeout

Receiving message, possible types:

- end_module

### Send: init_module

Demande l'initialisation du module dont le numéro est en message

```json
{
    "type": "init_module",
    "target": "board",
    "message": {
        "position": 0,
        "time_max": 10,
        "win_condition": "cyan",
        "type": "colors"
    }
}
```

### Send: timeout

Envoie un signal de fin de module pour temps écoulé. Position du module en message

```json
{
    "type": "timeout",
    "sender": "site",
    "message": 5
}
```

### Get: end_module

Reçoit la notification de fin de module, avec le résultat du module et sa position

```json
{
    "type": "end_module",
    "target": "site",
    "message": {
        "status": "KO/OK", 
        "position": 5
    }
}
```

## Board

Sending messages, available types:

- end_module

Receiving message, possible types:

- init_module
- timeout

### Send : end_module

Envoie un signal de fin de module, avec le résultat du module et sa position

```json
{
    "type": "end_module",
    "sender": "board",
    "message": {
        "status": "KO", 
        "position": 5
    } 
}
```

### Get: init_module

Envoie un message de début de module, avec le module dans le message

```json
{
    "type": "init_module",
    "target": "board",
    "message": {
        "position": 0,
        "time_max": 10,
        "win_condition": "cyan",
        "type": "colors"
    }
}
```

### Get: timeout

Reçoit une  notification de timeout, avec la position du module en message

```json
{
    "type": "timeout",
    "target": "board",
    "message": 5 
}
```