# Configuration du serveur Apache2

_Script en cours de création pour une automatisation._

**les paquets utiliser :**
* apt install apache2
* apt install python
* apt install python3-pip
* apt install libapache2-mod-python

**Commande à executer :**
* sudo a2dismod mpm_event > _désactivons les processus multithreading._
* sudo a2enmod mpm_prefork cgi > _permission explicite d’exécuter des scripts_
* sudo a2enmod alias
* sudo a2enmod cgi


**Fichier à modifier :**
* sudo nano /etc/apache2/sites-enabled/000-default.conf

        <Directory /var/www/html>
            Options +ExecCGI
            DirectoryIndex index.py
            AllowOverride All
        </Directory>
        AddHandler cgi-script .py

        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf

**Enregistrez et quittez le fichier. Pour appliquer ces modifications, redémarrez Apache.**
* sudo service apache2 restart

**Vérification si le serveur exécute les scripts Python**

Créer un fichier index.py à la racine (/var/www/html)

Insérer le code suivant : 
```python
#!/usr/bin/env python
import cgi
import cgitb
cgitb.enable()

print("Content-Type: text/html")
print("\n<b>Hello python</b>")

```
**Données les droits 755 au fichier index.py :**
* sudo chmod 755 index.py

Vous pouvez aller sur l'adresse IP de votre serveur et vérifier !
