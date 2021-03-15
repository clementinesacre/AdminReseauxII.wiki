# Analyse du service

## Besoins techniques

### Cahier des charges
“Au niveau des employés, il est intéressant que vous proposiez un plan d’adressage IP, mais il ne vous est pas demandé de gérer la configuration IP des postes fixes et du réseau Wifi. Vous pourrez utiliser des IPs fixes pour implémenter l’adressage. Il faut cependant vous assurer que les postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web). Il vous est demandé de ne pas vous reposer sur les services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. Un contrôle du trafic Web généré par les employés est souhaitable. Il peut en outre être intéressant de réfléchir à la gestion des identités des employés pour l’utilisation des services internes.“

### Demandes fonctionnelles 
* Mise en place d'un SOA interne
* Mise en place d'un résolveur
* Plan d’adressage IP
* Mettre en place un contrôle de trafic web généré par les employés
* Gestion des identités des employés au niveau des services internes
* Intranet géré par le ERP web

## Solutions possibles

<table>
	<tr>
		<th></th>
		<th>Bind9</th>
		<th>OpenDNS</th>
		<th>DNSWatch</th>
		<th>Cloudflare</th>
	</tr>
	<tr>
		<th>Rapidité/performance</th>
		<td>n/a</td>
		<td>oui (18)</td>
		<td>n/a</td>
		<td>oui (22)</td>
	</tr>
	<tr>
		<th>Stabilité</th>
		<td>connu pour sa stabilité (11)</td>
		<td>oui (19)</td>
		<td>n/a</td>
		<td>non (21)</td>
	</tr>
	<tr>
		<th>Confidentialité des données</th>
		<td>n/a</td>
		<td>non (22)</td>
		<td>oui</td>
		<td>à moitié</td>
	</tr>
	<tr>
		<th>Sécurité</th>
		<td>à moitié</td>
		<td>oui</td>
		<td>à moitié</td>
		<td>à moitié</td>
	</tr>
</table>
(18)(19)(20)(21)(22)(23)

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

Pour l'intranet, celui-ci va être implémenté par Apache (plus d'informations voir : [Service Web](https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-Web))

## Etapes de configuration

- [ ] Installer Bind9

- [ ] Implémenter Bind en tant que SOA interne (avec les différents fichiers de configurations et de zones)
   - [ ] Modifier le fichier named.conf.options en précisant les instructions adéquates
   - [ ] Créer le fichier de zone l2-1.ephec-ti.be dans le répertoire master et y mettre les instructions adéquates
   - [ ] Créer le fichier reverse 0.16.172.in-addr.arpa dans le répertoire master et y mettre les instructions adéquates
   - [ ] Préciser les deux fichiers de zone créés dans le named.conf.default-zones

- [ ] Implémenter Bind en tant que résolveur
   - [ ] Création de la zone de recherche directe fresh.local, copier le modèle de zone db.local en le renommant en db.fresh.local
   - [ ] Création de la zone de recherche inversée fresh.local
   - [ ] Paramétrage de named.conf.local avec les zones