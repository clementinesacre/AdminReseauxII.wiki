## Division des VPS
Nous avons décidé de séparer les différents services dans nos VPS correspondants. Tous les services qui ne doivent pas être accessible depuis l'extérieur sont regrouper dans un même VPS.

Concernant les autres services, ils seront repartis sur les 2 autres VPS.

### Répartition
<details>
<pre>
VPS-clémentine : TEST
VPS-julie : Zone DMZ.
VPS-ikram : Zone INTERNE.
</pre>
</details>

## Schémas
### SCHÉMA LOGIQUE
Voici un premier schéma logique de notre réseau.

![](https://github.com/clementinesacre/AdminReseauxII/blob/main/img/schema_infrastructurev7.png)

Il y a plusieurs zones.

### Zones
- Zone [INTERNE](#interne)
- Zone [DMZ](#dmz)
- Zone [ENTREPRISE](#entreprise)
#### Interne

Cette zone est la zone sécurisé, dans lequel on retrouve tous les services internes à l'entreprise ainsi que les données qualifiées comme "sensibles".

Dans cette zone on retrouve : 
* Le **_SOA Interne_** qui est le responsable de toutes les informations concernant la zone.
* Le site web **_ERP_** uniquement accessible sur le réseau interne.
* Le **_Resolveur_** qui est le serveur qui se charge de répondre aux requêtes récursives des clients.
* La **_Base de donnée_** contenant les données sensibles. Elle ne sera accessible que par les serveurs web et elle ne doit **JAMAIS** être disponible depuis l'Internet !

  > Configuration du `firewall` pour que seules les requêtes venant de notre serveur web puissent accéder à notre base de données.

#### DMZ
 
Cette zone est la zone dites "Démilitarisée" et elle contient tous les services qui sont accessible aussi bien depuis l'extérieur que l'intérieur.

Dans cette zone on retrouve : 
* Le **_SOA Externe_** qui est le responsable de toutes les informations concernant la zone.
* Les sites web tels que **_b2b.woodytoys.be_** ET **_www.woodytoys.be_**, ils doivent être accessibles depuis le réseau externe.
* Le service **_Mail_** ET **_VoIP_** .

#### Entreprise

Cette zone est la zone 'Entreprise' et qui contient plusieurs sous-réseau.

Chaque sous-réseau contient une adresse IP et il aura accès à la zone interne ainsi que externe.

**RÉPARTITION**

1. Atelier avec IP : `192.168.1.0`
2. Direction avec IP : `192.168.2.0`
3. Commerciaux avec IP : `192.168.3.0` 
4. Comptabilité avec IP : `192.168.4.0`
5. Secretaria avec IP : `192.168.5.0`

### SCHÉMA PRATIQUE

![](https://github.com/clementinesacre/AdminReseauxII/blob/main/img/schema_reseauv4.png)

Dans un premier temps, chaque VPS est sécurisé avec **Fail2Ban** et **UFW** (pour plus d'information [Fail2Ban et UFW](https://github.com/clementinesacre/AdminReseauxII/wiki/Sécurisation-du-prototype))

Comme indiqué précédemment, nos VPS sont divisé comme suit. 
* Le VPS-IKRAM est la zone dite 'INTERNE' et contient les différents services tels que SOA-INT, ERP et RESOLVER.
* Le VPS-JULIE est la zone dite 'DMZ' et contient les services accessible depuis l'extérieur tels que le SOA-EXT, WEB, VOIP et MAIL.

Les ports exposés par les VPS sont indiqués dans le schéma précédent.

### Configuration transposable

Il serait possible de transposer les configurations dans l'entreprise.

En travaillant avec le fichier `docker-compose` (notre cas), cela nous permet de travailler, d'une manière détournée, avec la "portabilité". 
Dans notre cas, le container docker exécuté sur notre VPS sera exactement le même que le container exécuté sur les machines de l'entreprise. Par conséquent, il n'y aura aucune / presque aucune variation entre les environnements de développement, de pré-production ou de production.

De plus, les fichiers de configuration sont bien séparés et ils respectent une hiérarchie expliquée dans chacune des documentation de nos services ce qui permettra aussi de modifier facilement les configurations.

> Il est important de comprendre les configurations réalisées pour les différents services et de respecter la documentation.

<h6>Toutes les sources peuvent être retrouvées [[ici|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-prototype]].</h6>