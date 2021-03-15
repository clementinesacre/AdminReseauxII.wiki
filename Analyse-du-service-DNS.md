# Analyse du service

## Besoins techniques

### Cahier des charges

“Au niveau des employés, il est intéressant que vous proposiez un plan d’adressage IP, mais il ne vous est pas demandé de gérer la configuration IP des postes fixes et du réseau Wifi. Vous pourrez utiliser des IPs fixes pour implémenter l’adressage. Il faut cependant vous assurer que les postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web). Il vous est demandé de ne pas vous reposer sur les services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. Un contrôle du traffic Web généré par les employés est souhaitable. Il peut en outre être intéressant de réfléchir à la gestion des identités des employés pour l’utilisation des services internes. “

### Demandes fonctionnelles

* Mise en place d'un SOA externe

## Solutions possibles

<details>
<summary>Bind9</summary>
Bind9 est un logiciel libre transparent, sous licence MPL 2.0 (= Mozilla Public License ; licence libre ([[1|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])). Les utilisateurs sont libres de lui ajouter des fonctionnalités et de contribuer à la communauté via [[Gitlab|https://gitlab.isc.org/isc-projects/bind9/-/blob/main/CONTRIBUTING.md]] ([[2|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]). Bind9 est le serveur de référence qui s’appuie directement sur les RFC (= ensemble de documents qui font référence auprès de la Communauté Internet et qui décrivent et aident à l'implémentation, débattent de la majorité des normes, standards, technologies et protocoles liés à Internet et aux réseaux en général. ([[3|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])) pour implémenter le protocole DNS ([[4|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]). 
</details>

<details>
<summary>OpenDNS</summary>
OpenDNS est un service cisco et DNS public ([[5|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]). C’est un fournisseur de DNS donc c’est lui qui se charge de dire vers quelle adresse IP est dirigé chaque nom de domaine, et ce gratuitement ([[6|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]). 
</details>

<details>
<summary>DNSWatch</summary>
DNSWatch est un fournisseur DNS sensible à la sécurité. Il est entièrement gratuit pour tous les utilisateurs, et n’offre pas de packages groupés comme OpenDNS. Mais il ne surveille aucune requête DNS ([[7|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]).
</details>

<details>
<summary>Cloudflare</summary>
Cloudflare est une entreprise américaine qui propose un réseau de distribution de contenu, des services de sécurité Internet et des services distribués de serveurs de noms de domaine. Cloudflare propose un serveur de noms de domaine gratuit pour tous les clients qui fonctionnent sur un réseau anycast (anycast = technique d'adressage et de routage permettant de rediriger les données vers le serveur informatique le « plus proche » ou le « plus efficace » selon la politique de routage ([[8|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])) ([[9|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]). 
Cloudflare permet la confidentialité des données ([[5|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]).
</details>

## Comparatif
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

## Solution choisie + détails

Nous avons décidé d’implémenter **Bind9** au niveau de nos différents DNS. La première raison pour laquelle nous l’avons choisi est que nous avons déjà pu exploiter celui-ci lors du premier quadrimestre, ce qui signifie que nous possédons déjà certaines bases dans le domaine. 
De plus, Bind9 est un des serveurs DNS les plus utilisés / populaires sur Internet ([[10|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]). 
Troisièmement, Bind9 possède une bonne prise en charge des plates-formes, il prend en charge Linux, NetBSD, FreeBSD, OpenBSD, macOS et Windows ([[11|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]).
Et enfin, c’est l’un des seuls serveurs DNS qui couvre toutes les fonctionnalités DNS de base ([[12|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]).

## Etapes de configuration

- [ ] Créer un container docker pour héberger le service et donc implémenter les informations nécessaires (dockercompose, dockerfile, ...)
- [ ] Installer Bind9
- [ ] Implémenter Bind9 en tant que SOA externe 
    - [ ] Adapter les fichiers de configuration pour accueillir les nouvelles zones et répondre aux requêtes adéquates
    - [ ] Fichier de zone 
        - [ ] RR NS
        - [ ] RR des sites web publics
        - [ ] RR MX (pour le mail)
        - [ ] RR SRV (pour le VoIP)
    - [ ] Fichier de zone reverse
        - [ ] NS
        - [ ] PTR
- [ ] Configurer la délégation au niveau de la zone parent en envoyant les informations nécessaires au professeur
- [ ] Le NS est joignable sur le port 53 (TCP/UDP)
- [ ] Le NS répond aux requêtes DNS sur la zone wtl2-1
- [ ] Le NS ne répond pas aux requêtes DNS pour d’autres zones
- [ ] Le DNS fonctionne aussi en IPv6