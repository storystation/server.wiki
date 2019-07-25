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

```
{
   story: {
      id: object id,
      user_id: integer,
      character_name: string,
      module: [
                { 
                  module_name: string,
                  module_active: boolean,
                  module_duration_max: integer (seconds),
                  module_duration_user: integer (seconds),
                  module_success: boolean,
                  module_success_condition : string
                },
                { ... }
              ],
      introduction: string,
      companion_name: string,
      ending: string,
      rating: double,
      total_duration: integer (minutes)
   }
}
```

### Modules

```
{
   module: {
      id: object id,
      
   }
}
```