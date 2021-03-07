## Zones
- Zone [Intranet](#intranet)
- Zone [DMZ](#dmz)
## Division des VPS
Nous avons décider de séparer les différents services dans nos VPS correspondants. Tous les services qui ne doivent pas être accessible depuis l'extérieur son regrouper dans un même VPS.

Concernant les autres services, ils seront repartis sur les 2 autres VPS.

### Répartition
<details>
<pre>
VPS-clémentine : À voir.
VPS-julie : Zone DMZ (accessible depuis extérieur et intérieur).
VPS-ikram : Zone intranet (ou zone sécurisé).
</pre>
</details>

### Intranet

Cette zone est la zone sécurisé, dans lequel on retrouve tous les services internes à l'entreprise ainsi que les données qualifiées comme "sensibles".

Dans cette zone on retrouve : 
* Le **_SOA Interne_** qui est le responsable de toutes les informations concernant la zone.
* Le site web **_ERP_** uniquement accessible sur le réseaux interne.
* Le **_Resolveur_** qui est le serveur qui se charge de répondre aux requêtes récursives des clients.

### DMZ
 
Cette zone est la zone dites "Démilitarisée" et elle contient tous les services qui sont accessible aussi bien depuis l'extérieur que l'intérieur.

Dans cette zone on retrouve : 
* Le **_SOA Externe_** qui est le responsable de toutes les informations concernant la zone.
* Les sites web tels que **_b2b.woodytoys.be_** ET **_www.woodytoys.be_**, ils sont accessibles depuis le réseaux externes.
* Le service **_Mail_** ET **_VoIP_** .

## Schémas

![](https://github.com/clementinesacre/AdminReseauxII/blob/main/img/schema_infrastructurev2.png)