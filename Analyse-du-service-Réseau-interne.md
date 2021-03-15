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

<details>
<summary>Bind9</summary>
Bind9 est un logiciel libre transparent, sous licence MPL 2.0 (= Mozilla Public License ; licence libre ([[1|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])). Les utilisateurs sont libres de lui ajouter des fonctionnalités et de contribuer à la communauté via [[Gitlab|https://gitlab.isc.org/isc-projects/bind9/-/blob/main/CONTRIBUTING.md]] ([[2|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]). Bind9 est le serveur de référence qui s’appuie directement sur les RFC (= ensemble de documents qui font référence auprès de la Communauté Internet et qui décrivent et aident à l'implémentation, débattent de la majorité des normes, standards, technologies et protocoles liés à Internet et aux réseaux en général. ([[3|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])) pour implémenter le protocole DNS ([[4|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]). 
</details>

<details>
<summary>Unbound</summary>
Unbound est un résolveur DNS de validation, récursif et de mise en cache.
L'implémentation C de Unbound est développée et maintenue par NLnet Labs. Elle est basée sur des idées et des algorithmes tirés d'un prototype Java développé par Verisign Labs, Nominet, Kirei et ep.net.
Unbound est conçu comme un ensemble de composants modulaires, de sorte que la validation DNSSEC (DNS sécurisé) et les stub-resolvers (qui ne fonctionnent pas comme un serveur, mais sont liés à une application) sont facilement réalisables. ([[5|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])
</details>

<details>
<summary>PowerDNS</summary>
PowerDNS est un serveur DNS qui fonctionne sur la plupart des dérivés d'Unix. PowerDNS propose un grand nombre de backends différents, allant de simples fichiers de zone de style BIND à des bases de données relationnelles et des algorithmes d'équilibrage de charge/de basculement. Un récurseur DNS est également inclus dans un programme séparé.
PowerDNS fournit un DNS faisant autorité, une résolution DNS, une préparation à l'intégration en entreprise, une API pour fournir des zones et des enregistrements et un devTools de débogage.
 

PowerDNS fournit des données DNS stockées dans des fichiers texte ou dans des bases de données tierces telles que MySQL, PostgreSQL, Microsoft SQL Server, Oracle ou Sybase. ([[6|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])
</details>

<details>
<summary>Dnsmasq</summary>
Dnsmasq (pour DNS masquerade ([[7|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])) est un transitaire DNS et un serveur DHCP léger et facile à configurer. Il est conçu pour fournir un DNS et, en option, un DHCP, à un petit réseau. Il peut servir les noms des machines locales qui ne sont pas dans le DNS global. Le serveur DHCP s'intègre au serveur DNS et permet aux machines avec des adresses allouées par DHCP d'apparaître dans le DNS avec des noms configurés soit dans chaque hôte, soit dans un fichier de configuration central.([[8|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]]) Dnsmasq prend en charge les normes Internet modernes telles que IPv6 et DNSSEC, l'amorçage du réseau avec prise en charge de BOOTP, PXE et TFTP. ([[7|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])
</details>

## Comparatif
<table>
	<tr>
		<th>Bind9</th>
		<th>Unbound</th>
		<th>PowerDNS</th>
		<th>Dnsmasq</th>
	</tr>
	<tr>
		<td>+ Utilisé par 70% des serveurs DNS - réputé</td>
		<td>+ Très sécurisé</td>
		<td>+ Très sécurisé</td>
		<td>+ Facile à configurer</td>
	</tr>
	<tr>
		<td>+ Documentation très complète</td>
		<td>+ Très rapide</td>
		<td>+ Grand nombre de backend différents</td>
		<td>+ Fourni aussi du DHCP et du TFTP</td>
	</tr>
	<tr>
		<td>+ Couvre toutes les fonctionnalités DNS de base</td>
		<td>+ Supporte sur FreeBSD, OpenBSD, NetBSD, Linux et Windows</td>
		<td>+ Facile à configurer</td>
		<td>+ Met en cache toutes les requêtes DNS, donc plus rapide</td>
	</tr>
	<tr>
		<td>+ Supporte Linux, NetBSD, FreeBSD, OpenBSD, macOs et Windows</td>
		<td>- Peu de documentation</td>
		<td>+ Fonctionne sur la plupart des dérivés d'Unix</td>
		<td>+ Fait pour les petites réseaux</td>
	</tr>
	<tr>
		<td>+ Supporte DNSSEC</td>
		<td></td>
		<td>+ Pour les petites installations</td>
		<td>- Documentation moyenne</td>
	</tr>
	<tr>
		<td>- Lourd en terme de code donc plus lent</td>
		<td></td>
		<td>+- Documentation correcte</td>
		<td></td>
	</tr>
	<tr>
		<td>- Compliqué à configurer</td>
		<td></td>
		<td></td>
		<td></td>
	</tr>
</table>
Sources utilisées : ([[9|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[10|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[6|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[11|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[12|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[13|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[14|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[8|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[7|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[15|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])

## Solution choisie + détails

Nous avons décidé d’implémenter **Bind9** au niveau de nos différents DNS. 


BIND (Berkeley Internet Name Domain) est le serveur DNS le plus utilisé de nos jours. Il est totalement open-source et fournit beaucoup de fonctionnalités (IPv6, DNSSEC, …). De plus, Bind offre de nombreux outils permettant la gestion d’un name serveur (nslookup, dig, host, …). Les avantages de Bind sont nombreux, par exemple, le fait qu’il soit populaire signifie qu’il a une large communauté et donc une bonne documentation. De plus, Bind est reconnu comme étant un serveur stable, il est l'un des seuls serveurs DNS qui couvre toutes les fonctionnalités DNS de base. Bind peut également être implémenté sur différents systèmes d’exploitation (Linux, Windows, macOS, …). ([[17|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])
 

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