## BESOIN TECHNIQUES

### Cahier des charges

Au niveau du service téléphonique,  il faut concevoir un nouveau plan d'adressage en téléphonie IP et doit reprendre les besoins suivants !

1. L'entreprise doit être ACCESSIBLE en VoIP depuis INTERNET
  
   > Adresse de contact est [contact@woodytoys.be](https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-VoIP/_edit)
   
   > Les appels doivent passer par le secrétariat 

2. Les employés de l’entreprise doivent pouvoir communiquer entre eux mais également communiquer avec l’extérieur. Les communications identifiées sont : 

<pre>
* Ouvriers : Disposent d'un poste de téléphone IP pour l'atelier et un autre pour le hangar afin de pouvoir joindre les autres départements internes.
* Secrétaire : Dispose d'un softphone lui permettant de joindre n'importe qui.
* Comptables : Possèdent un numéro unique permettant de joindre le premier comptable disponible et d'un numéro spécifique par bureau afin de joindre aussi bien l'extérieur que l'intérieur.
* Commerciaux : Disposent de smartphones pour téléphoner en déplacement et un numéro dans le bureau pour joindre tout le monde (compris intérieur et extérieur) sauf le directeur.
* Direction : Ne peut être joindre que par le secrétariat et un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur.
</pre>

3. Tous les employés disposent d'une boîte vocale.

### Demandes fonctionnelles 
* Mise en place d'un serveur VoIP
* Un plan de numérotation
* Connexion des utilisateurs (plusieurs postes)
* Mise en place d'un firewall

## Solutions possibles

Après quelques recherches, nous avons trouvé plusieurs solutions pour la réalisation d'un serveur VoIP.

### **_ASTERSK_**

<details>

Asterisk est un framework de communication open-source qui constitue la base de nombreux systèmes PBX commerciaux basés sur Asterisk et fournit les éléments de base nécessaires pour créer des solutions et des applications Asterisk personnalisées. Il est fort répandu et il est le leader sur le marché des PBX VoIP open source. Asterisk peut fonctionner sous Linux, BSD, OS X et Windows, et fonctionne avec la plupart des téléphones et softphones compatibles SIP.

</details>

### **_Elastix_**

<details>

Son moteur de téléphonie est alimenté par 3CX et il permet aux utilisateurs d'avoir le contrôle de leurs appareils IP tels que les téléphones, les passerelles, les lignes réseau et de ne pas être obligés d'acheter des équipements d'un seul fabricant.

</details>

</details>

### **_Skype Connect_**

<details>

Skype Connect est un système PBX SIP proposé pour les professionnels avec un système de location de canaux et est basé sur le Cloud PBX. Malheureusement il n'est pas open source.

</details>

## Solution choisie + détails

Pour le service VoIP, nous avons décidé de choisir Asterisk et ce, pour plusieurs raisons.

Asterisk est fort répandu et Open-Source même s'il est vrai qu'il possède une documentation assez minimaliste si l'on compare à d'autres services qui seront utilisé dans ce projet et ne comprend que la configuration de base. Malgré cela, il possède une grande communauté derrière lui et ils proposent du 'contenu' comme tutoriels et autres, ce qui permet de mieux comprendre son utilisation. Des mise à jours sont réalisées assez souvent ce qui indique qu'il est bien maintenu.

Il nous permet de créer de nouveaux utilisateurs tant au niveau VoIP qu'au niveau d'e-mails ce qui correspond à nos besoins pour le projet.

## Etapes de configuration

- [ ] Création d'un fichier _docker-compose.yml_ 
   - [ ] Installations des outils nécessaire pour notre image

- [ ] Implémentation des fichiers de configuration
- [ ] Exposition des ports nécessaires
- [ ] Firewall pour proteger le service

## Plan de numérotation

Chaque département est séparé dans des groupes différents ( chaque groupe possède un numéro différent ), cela nous permettra de gérer les différentes communication plus facilement.

Nous pourrons limiter les appels en fonction des besoins décrits précédemment (voir [Cahier des charges](#cahierdescharges)). Par exemple, n'importe qui voudra contacter la direction devra passer par le secrétariat.

Lorsque un utilisateur voudra acceder à sa boite vocale, il devra simplement composer le numéro 1.

| Département | Numéro |
| --------- | ------|
| **Direction**  | 100  |
| **Comptabilité**  | 200  |
| **Comptabilité** (1)  | 201  |
| **Comptabilité** (2) | 202  |
| **Secrétariat**  | 300  |
| **Commercial**  | 400  |
| **Commercial en extérieur**  | 401  |
| **Atelier**  | 500  |
| **Hangar**  | 501  |
| **Boite vocale**  | 1  |