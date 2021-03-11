# Configuration

Toutes les fonctionnalités ont été configurées (cfr [[étapes|https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-DNS#etapes-de-configuration]]).

### Voici les fonctionnalités qui fonctionnent :

* Installer Bind9
    1. sudo apt-get install bind9 <br>
	→ installer bind
    2. sudo apt install bind9-doc dnsutils resolvconf ufw python-ply-doc <br>
	→ ?
    3. ps -ef | grep named <br>
        → vérifier que le processus named est bien initialisé)
    4. netstat -ltnu | grep :53 <br>
        → vérifier que le service dns écoute bien sur le port 53)

* Implémenter Bind9 (avec les différents fichiers de configuration et de zone) en tant que SOA
    * à détailler


### Ne fonctionnent pas :

Fonctionnalité X : Accès refusés aux clients internes. Message de log : <..... >. Pistes suivies : <........ >