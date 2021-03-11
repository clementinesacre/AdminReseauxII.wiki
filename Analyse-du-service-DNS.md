# Analyse du service

## Besoins techniques

### Cahier des charges
“aller cherche le bon texte“

### Demandes fonctionnelles 
* Mise en place d'un SOA externe
* voir les autres demandes

## Solutions possibles

<details>
<summary>Bind9</summary>
Bind9 est un logiciel libre transparent, sous licence MPL 2.0 (= Mozilla Public License ; licence libre (7)). Les utilisateurs sont libres de lui ajouter des fonctionnalités et de contribuer à la communauté via [[Gitlab|https://gitlab.isc.org/isc-projects/bind9/-/blob/main/CONTRIBUTING.md]] (1). Bind9 est le serveur de référence qui s’appuie directement sur les RFC (= ensemble de documents qui font référence auprès de la Communauté Internet et qui décrivent et aident à l'implémentation, débattent de la majorité des normes, standards, technologies et protocoles liés à Internet et aux réseaux en général. (8)) pour implémenter le protocole DNS (2).
</details>

<details>
<summary>OpenDNS</summary>
OpenDNS est un service cisco et DNS public (4). C’est un fournisseur de DNS donc c’est lui qui se charge de dire vers quelle adresse IP est dirigé chaque nom de domaine, et ce gratuitement (3). 
</details>

<details>
<summary>DNSWatch</summary>
DNSWatch est un fournisseur DNS sensible à la sécurité. Il est entièrement gratuit pour tous les utilisateurs, et n’offre pas de packages groupés comme OpenDNS. Mais il ne surveille aucune requête DNS (6).
</details>

<details>
<summary>Cloudflare</summary>
Cloudflare est une entreprise américaine qui propose un réseau de distribution de contenu, des services de sécurité Internet et des services distribués de serveurs de noms de domaine. Cloudflare propose un serveur de noms de domaine gratuit pour tous les clients qui fonctionnent sur un réseau anycast (anycast = technique d'adressage et de routage permettant de rediriger les données vers le serveur informatique le « plus proche » ou le « plus efficace » selon la politique de routage (9)) (5). 
Cloudflare permet la confidentialité des données (4).
</details>

## Solution choisie + détails

Nous avons décidé d’implémenter **Bind9** au niveau de nos différents DNS. La première raison pour laquelle nous l’avons choisi est que nous avons déjà pu exploiter celui-ci lors du premier quadrimestre, ce qui signifie que nous possédons déjà certaines bases dans le domaine. 
De plus, Bind9 est un des serveur DNS les plus utilisé / populaire sur Internet (10). 
Troisièmement, Bind9 possède une bonne prise en charge des plates-formes, il prend en charge Linux, NetBSD, FreeBSD, OpenBSD, macOS et Windows (11).
Et enfin, c’est l’un des seuls serveurs DNS qui couvre toutes les fonctionnalités DNS de base (12).

## Etapes de configuration

- [ ] Installer Bind9

- [ ] Implémenter Bind en tant que SOA externe (avec les différents fichiers de configurations et de zones) 
   - [ ] à développer