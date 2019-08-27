## Site

Sending message, available types:

- init_module
- timeout

Receiving message, possible types:

- end_module

### Send: init_module

```json
{
    "type": "init_module",
    "sender": "site",
    "module": {
        "position": 0
    }
}
```

### Send: timeout

```json
{
    "type": "timeout",
    "sender": "site",
    "message": int(Module Position)
}
```

### Get: end_module

```json
{
    "type": "timeout",
    "sender": "site",
    "message": int(Module Position)
}
```

## Board

Sending messages, available types:

- end_module

Receiving message, possible types:

- init_module
- timeout

### Get: init_module

```json
{
    "type": "init_module",
    "sender": "site",
    "module": {
        "position": 0,
        "time_max": 10,
        "win_condition": ["cyan"],
        "type": "colors"
    }
}
```