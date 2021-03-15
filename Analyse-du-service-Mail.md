# Analyse du service

## Besoins techniques

### Cahier des charges

“L’entreprise fournit une adresse mail à chacun de ses employés, au format nom.prenom@woodytoys.be. Elle dispose également d’adresse mail génériques, dont actuellement : — contact@woodytoys.be, redirigée chez la secrétaire — b2b@woodytoys.be, redirigée sur les commerciaux Les employés doivent pouvoir consulter leur courrier électronique et en envoyer à l’aide d’un client mail classique (i.e. pas webmail en interne) depuis l’entreprise. Ils doivent également être en mesure d’utiliser leur mail en déplacement ou à domicile. ”

### Demandes fonctionnelles

* Implémenter un serveur mail
* Mettre en place des adresses mails pour chacun des employés au format nom.prenom@woodytoys.be, ainsi que des adresses mails génériques ( contact@woodytoys.be et b2b@woodytoys.be)
* Possibilité de consulter le courrier électronique
* Possibilité d’envoyer des mails via un client mail classique
* Possibilité d’utiliser les adresses mails en déplacement ou à domicile

## Solutions possibles
 
<details>
<summary>Postfix</summary>
Postfix est un serveur de messagerie électronique et un logiciel libre développé par Wietse Venema et plusieurs contributeurs. Il se charge de la livraison de courriers électroniques. 
Postfix a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique [[Sendmail|https://fr.wikipedia.org/wiki/Sendmail]].
Il est le serveur de courriel par défaut dans plusieurs systèmes de type UNIX, comme Mac OS X, NetBSD3, diverses distributions GNU/Linux, … .
Postfix permet d'éviter bon nombre de spams sans même devoir scanner les contenus de message. De plus, Postfix supporte le protocole IPv6 depuis sa version 2.24. ([[1|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])
</details>

<details>
<summary>Agixen</summary>
Axigen est un serveur de messagerie complet, doté d’un support technique qui offre vitesse, sécurité et fiabilité.
Son système de stockage intelligent et à sécurité intégrée permet d'éviter toute interruption de service ou perte de données. Il assure une migration automatique à partir de n'importe quel serveur de messagerie tiers et permet d'élaborer des solutions plus performantes et plus attrayantes. 
Les principaux services comprennent SMTP, IMAP ou POP3, serveur de liste, WebMail localisé dans plus de 20 langues, interface mobile Web Mail, journalisation ou rapports avancés, administration centralisée WEB ou CLI. ([[2|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])
Axigen est recommandé pour les petites entreprises, les projets d'intégration ou les environnements de test. ([[3|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])
</details>

<details>
<summary>SurgeMail</summary>
SurgeMail est un serveur de messagerie de classe entreprise complet avec une messagerie intégrée basée sur le Web, une administration des comptes et du serveur basée sur le Web. 
SurgeMail dispose de nombreuses fonctionnalités pour les systèmes à haute fiabilité, telles que la gestion de spams ([[4|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]]), la mise en miroir intégrée du serveur (=processus par lequel une réplique exacte d'un serveur est créée en permanence au moment de l'exécution. Utilisé pour la continuité des activités, la reprise après sinistre et la sauvegarde. ([[5|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])) et la prise en charge des configurations cluster et proxy, le stockage du courrier basé sur NFS, etc. ([[6|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])
</details>

<details>
<summary>Exim</summary>
Exim est un agent de transfert de courrier (MTA) utilisé sur les systèmes d'exploitation de type Unix. C’est un logiciel libre distribué sous les termes de la Licence Publique Générale [[GNU|https://en.wikipedia.org/wiki/GNU_General_Public_License]], et il a pour but d'être un agent de transfert de courrier général et flexible avec des facilités étendues pour vérifier le courrier électronique entrant. ([[7|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])
</details>

## Comparatif
<table>
	<tr>
		<th></th>
		<th>Postfix</th>
		<th>Agixen</th>
		<th>Exim</th>
		<th>SurgeMail</th>
	</tr>
	<tr>
		<th>OS</th>
		<td>Linux, macOS</td>
		<td>Linux, Windows</td>
		<td>Linuw, Windows, macOS</td>
		<td>Linux, Windows</td>
	</tr>
	<tr>
		<th>SMTP</th>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
	</tr>
	<tr>
		<th>POP3</th>
		<td>via Dovecot</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
	</tr>
	<tr>
		<th>IMAP</th>
		<td>via Dovecot</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
	</tr>
	<tr>
		<th>IPv6</th>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui ([[8|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])</td>
	</tr>
	<tr>
		<th>Support/documentation</th>
		<td>Semble très complète</td>
		<td>Semble très faible</td>
		<td>Semble faible</td>
		<td>Semble presque complet</td>
	</tr>
	<tr>
		<th>Public</th>
		<td>?</td>
		<td>Petit projet</td>
		<td>?</td>
		<td>Grosse entreprise</td>
	</tr>
	<tr>
		<th>License</th>
		<td>IBM Public License - gratuit</td>
		<td>Propriétaire - gratuit pour 5 domaines, 5 utilisateurs, 5 groupes</td>
		<td>GPLv2+ - gratuit</td>
		<td>Gratuit pour 5 home</td>
	</tr>
</table>
La plupart des informations reprises dans ce tableau proviennent de cette [[page|https://en.wikipedia.org/wiki/Comparison_of_mail_servers]].

## Solutions choisies + détails

Nous avons décidé d’implémenter **Postfix** au niveau de notre serveur mail. La principale raison est que Postfix possède énormément de documentation, ce qui rend la découverte et l’implémentation du service beaucoup plus abordables et claires.
Postfix est également très simple à administrer, ce qui permet donc de mieux sécuriser, surtout que c’est un serveur de messagerie orienté sécurité. ([[9|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])([[10|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]]) De plus, Postfix ne possède pas de limite d’utilisateurs au delà de laquelle il faut payer (?? pas français).



L’utilisation de Postfix implique l’utilisation d’un autre serveur pour les protocoles IMAP et POP.
Ce service est **Dovecot**. Dovecot est un serveur IMAP et POP3 open-source pour les systèmes d'exploitation de type Unix, écrit principalement dans un souci de sécurité. C’est un serveur de messagerie open-source léger, rapide et facile à configurer. ([[11|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Mail]])


Nous avons également décidé de prendre un webmail afin de pouvoir accéder à ses mails depuis l'extérieur. Le webmail choisi est **Gmail**, via la fonctionnalité _Comptes et importation_. Nous avons choisi ce dernier pour sa facilité d'utilisation, son interface graphique très ergonomique et sa grande renommée.

## Etapes de configuration

- [ ] Installer Postfix et l’implémenter (en tant que serveur SMTP) (spécifier la manière dont Postfix écoute le réseau, gestion du domaine, gérer les spams, …) 
- [ ] Installer Dovecot et l’implémenter (en tant que serveur POP et IMAP)
- [ ] Implémenter et configurer un webmail (pour pour gérer l'accès aux mails de l'extérieur)
- [ ] Chaque employé doit possèder une adresse mail
- [ ] Créer l'adresse 'contact@wtl2-1.ephec.be'
- [ ] Rediriger les mails depuis contact@woodytoys.be vers b2b@woodytoys.be
- [ ] Implémenter un annuaire afin de lier les boites mail à une gestion centralisée des identités
- [ ] Les boites mail doivent être consultables
    - [ ] depuis le serveur via le fichier mailbox
    - [ ] depuis l'entreprise via POP/IMAP
    - [ ] depuis n'importe où via POP/IMAP
- [ ] Possibilité d'envoyer un mail 
    - [ ] depuis une adresse de l'entreprise vers l'extérieur
    - [ ] depuis n'importe quelle adresse vers une adresse de l'entreprise
    - [ ] entre personnes de l'entreprise
- [ ] Le service mail fonctionne également en IPv6
- [ ] Préciser le MX dans le SOA externe
- [ ] Dans le firewall, préciser un port forward afin de rediriger l'accès aux mails vers le servermail