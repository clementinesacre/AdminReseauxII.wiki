# Configuration

Toutes les fonctionnalités ont été configurées (cfr [[étapes|https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-DNS#etapes-de-configuration]]). **(/!\ changer le lien, il n'est pas bon)**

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
    * Modifier le fichier named.conf.options en précisant les instructions adéquates
        1. cd /etc/bind/ <br>
	    → aller dans le bon répertoire
        2. sudo nano named.conf.options <br>
	    → modifier named.conf.options avec les informations nécessaires

    * Créer le fichier de zone l2-1.ephec-ti.be dans le répertoire master et y mettre les instructions adéquates
        1. sudo mkdir master <br>
	    → créer un nouveau répertoire 'master' dans le répertoire /etc/bind
        2. cd master <br>
	    → s'y rendre
        3. sudo nano l2-1.ephec-ti.be <br>
	    → créer le fichier de zone en y plaçant les informations adéquates

    * Créer le fichier reverse 0.16.172.in-addr.arpa dans le répertoire master et y mettre les instructions adéquates
        1. sudo nano 0.16.172.in-addr.arpa <br>
	    → créer le fichier de zone en y plaçant les informations adéquates, toujours dans le dossier master

    * Préciser les deux fichiers de zone créés dans le named.conf.default-zones

* cd ..
* sudo nano named.conf.default-zones

A FINIR + rajouter étapes résolveur

### Ne fonctionnent pas :

Fonctionnalité X : Accès refusés aux clients internes. Message de log : <..... >. Pistes suivies : <........ >