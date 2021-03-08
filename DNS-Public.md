# Analyse du service

## Besoins techniques

### Cahier des charges

“Au niveau des employés, il est intéressant que vous proposiez un plan d’adressage IP, mais il ne vous est pas demandé de gérer la configuration IP des postes fixes et du réseau Wifi. Vous pourrez utiliser des IPs fixes pour implémenter l’adressage. Il faut cependant vous assurer que les postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web). Il vous est demandé de ne pas vous reposer sur les services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. Un contrôle du trafic Web généré par les employés est souhaitable. Il peut en outre être intéressant de réfléchir à la gestion des identités des employés pour l’utilisation des services internes.“

### Demandes fonctionnelles dérivées du cahier des charges

Mise en place de 2 serveurs DNS (ce qui va rendre l’accès possible aux différents services internes et externes), un SOA autoritaire en interne et un SOA autoritaire en externe.
Mise en place d’un serveur web.
Mise en place d’un résolveur pour permettre aux clients d’accéder aux différents services.
Plan d’adressage IP
Mettre en place un contrôle de trafic web généré par les employés
Gestion des identités des employés au niveau des services internes

## Solutions possibles

Bind9
Bind9 est un logiciel libre transparent, sous licence MPL 2.0 (= Mozilla Public License ; licence libre (7)). Les utilisateurs sont libres de lui ajouter des fonctionnalités et de contribuer à la communauté via Gitlab [https://gitlab.isc.org/isc-projects/bind9/-/blob/main/CONTRIBUTING.md] (1). Bind9 est le serveur de référence qui s’appuie directement sur les RFC (= ensemble de documents qui font référence auprès de la Communauté Internet et qui décrivent et aident à l'implémentation, débattent de la majorité des normes, standards, technologies et protocoles liés à Internet et aux réseaux en général. (8)) pour implémenter le protocole DNS (2).

OpenDNS
OpenDNS est un service cisco et DNS public (4). C’est un fournisseur de DNS donc c’est lui qui se charge de dire vers quelle adresse IP est dirigé chaque nom de domaine, et ce gratuitement (3). 

DNSWatch
DNSWatch est un fournisseur DNS sensible à la sécurité. Il est entièrement gratuit pour tous les utilisateurs, et n’offre pas de packages groupés comme OpenDNS. Mais il ne surveille aucune requête DNS (6).

Cloudflare
Cloudflare est une entreprise américaine qui propose un réseau de distribution de contenu, des services de sécurité Internet et des services distribués de serveurs de noms de domaine. Cloudflare propose un serveur de noms de domaine gratuit pour tous les clients qui fonctionnent sur un réseau anycast (anycast = technique d'adressage et de routage permettant de rediriger les données vers le serveur informatique le « plus proche » ou le « plus efficace » selon la politique de routage (9)) (5). 
Cloudflare permet la confidentialité des données (4).

## Etapes de configuration

A. installer bind :
sudo apt-get update
	→ installer les mises à jour, mettre à jour le système 
sudo apt-get install bind9
	→ installer bind
sudo apt install bind9-doc dnsutils resolvconf ufw python-ply-doc 
	→ ?
ps -ef | grep named 
→ vérifier que le processus named est bien initialisé)
netstat -ltnu | grep :53 
→ vérifier que le service dns écoute bien sur le port 53)

B. Implémenter bind :
aller dans /etc/bind/
modifier named.com.options en rajoutant les informations adéquates ()
	sudo nano named.conf.options
listen-on {any;};
	ajouter allow-recursion {127.0.0.1;};
	recursion no;
	allow-query {
		127.0.0.1;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
};
allow-transfert {
	none ;
}
→ noter ce genre d’informations dans documentation > fichiers de configuration ?
cc

C. 

sudo mkdir master
cd master
sudo nano l2-1.ephec-ti.be
	$ORIGIN l2-1.ephec-ti.be.
	$TTL 86400
	@               IN     SOA      soa.l2-1.ephec-ti.be.     l2-1.ephec.be. (
									2001062501 ; serial
									21600      ; refresh after 6 hours
									3600       ; retry after 1 hour
									604800     ; expire after 1 week
									86400 )    ; minimum TTL of 1 day

					IN     NS       soa.l2-1.ephec-ti.be. 

	erp     IN      A               172.16.0.3 
	soa     IN      A               172.16.0.2
	resolv  IN      A               172.16.0.1
	
sudo nano 0.16.172.in-addr.arpa
	$ORIGIN 0.16.172.in-addr.arpa.
	$TTL 86400
	@               IN     SOA      soa.l2-1.ephec-ti.be.     l2-1.ephec.be. (
									2001062501 ; serial
									21600      ; refresh after 6 hours
									3600       ; retry after 1 hour
									604800     ; expire after 1 week
									86400 )    ; minimum TTL of 1 day

					IN     NS       soa.l2-1.ephec-ti.be.

	1               PTR             resolv.l2-1.ephec-ti.be.
	2               PTR             soa.l2-1.ephec-ti.be.
	3               PTR             erp.l2-1.ephec-ti.be.
	

cd ..
sudo nano named.conf.defaulot-zones
	// ZONE INTERNE
	zone "l2-1.ephec-ti.be"{
			type master;
			file "/etc/bind/master/l2-1.ephec-ti.be";
	};

	// ZONE REVERSE DE LA ZONE INTERNE
	zone "0.16.172-in-addr.arpa" {
			type master;
			file "/etc/bind/master/0.16.172-in-addr.arpa";
	};

	
sudo named-checkzone l2-1.ephec-ti.be l2-1.ephec-ti.be 
sudo named-checkzone 0.16.172.in-addr.arpa 0.16.172.in-addr.arpa 
sudo named-checkconf named.conf.options
sudo named-checkconf named.conf.default-zones


cd etc/bind
sudo mkdir resolver
cd resolver
sudo nano named.conf 



# Guide de maintenance
### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans le répertoire [SOA-INTERNE](https://github.com/clementinesacre/AdminReseauxII/tree/main/SOA-INTERNE) et [RESOLVER](https://github.com/clementinesacre/AdminReseauxII/tree/main/RESOLVER) .

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_SOA-INTERNE_** se retrouvent dans le répertoire **_SOA-INTERNE_**.
   1. Le fichier named.conf.options contient la configuration générale du **_SOA-INTERNE_**.
   2. Le fichier named.conf.default-zones contient les zones correspondantes au **_SOA-INTERNE_**.
   3. Un répertoire **_MASTER_** qui contient les fichiers des zones (zone INTERNE et la zone REVERSE associée).
* Les fichiers de configuration du **_RESOLVER_** se retrouvent dans le répertoire **_RESOLVER_**.
   1. Le fichier named.conf qui contient la configuration générale du **_RESOLVER_**

#### Fichiers pour SOA-INTERNE
Le SOA-INTERNE contient d'abord un premier fichier `named.conf.options` et il contient un certain nombre de directives permettant de définir des options de configuration globale pour le serveur. 
Il a été modifié comme suit : 

<details>
<pre>
options {
	directory "/var/cache/bind";

	// forwarders {
	// 	0.0.0.0;
	// };

	dnssec-validation auto;
	

	      listen-on-v6 { any; };
        listen-on { any; };

      
        recursion no;
        # Uniquement les requêtes autorisé le réseau interne
        allow-query  {
                172.16.0.0/24;
                192.168.1.0/24;
                192.168.2.0/24;
                192.168.3.0/24;
                192.168.4.0/24;
                192.168.5.0/24;
                127.0.0.1;
        };

        allow-transfer {
                none;
        };

};
</pre>
</details>

Puis, il contient un autre fichier `named.conf.local` qui permet de déclarer les nouvelles zones pour lesquelles le serveur fait autorité.

<details>

```shell
// ZONE INTERNE
zone "l2-1.ephec-ti.be"{
        type master;
        file "/etc/bind/master/l2-1.ephec-ti.be";
};

// ZONE REVERSE DE LA ZONE INTERNE
zone "0.16.172-in-addr.arpa" {
        type master;
        file "/etc/bind/master/0.16.172-in-addr.arpa";
};
``` 
</details>

#### Fichiers de zones

Dans un premier temps, nous avons crée le fichier de zone `l2-1.ephec-ti.be`.
<details>

```shell
$ORIGIN l2-1.ephec-ti.be.
$TTL 86400
@               IN     SOA      soa.l2-1.ephec-ti.be.     l2-1.ephec.be. (
                                2001062501 ; serial
                                21600      ; refresh after 6 hours
                                3600       ; retry after 1 hour
                                604800     ; expire after 1 week
                                86400 )    ; minimum TTL of 1 day

                IN     NS       soa.l2-1.ephec-ti.be. 

erp     IN      A               172.16.0.3 
soa     IN      A               172.16.0.2
resolv  IN      A               172.16.0.1
``` 

</details>

Puis, nous avons créé la zone inverse appelé `0.16.172.in-addr.arpa`.

<details>

```shell
$ORIGIN 0.16.172.in-addr.arpa.
$TTL 86400
@	     	IN     SOA    	soa.l2-1.ephec-ti.be.     l2-1.ephec.be. (
                    		2001062501 ; serial
                    		21600      ; refresh after 6 hours
                    		3600       ; retry after 1 hour
                    		604800     ; expire after 1 week
                    		86400 )    ; minimum TTL of 1 day

      		IN     NS     	soa.l2-1.ephec-ti.be.

1		PTR		resolv.l2-1.ephec-ti.be.
2		PTR		soa.l2-1.ephec-ti.be.
3		PTR		erp.l2-1.ephec-ti.be. 
``` 

</details>

#### Fichiers pour RESOLVER
Le RESOLVER ne contient qu'un seul fichier nommé `named.conf`. Voici sa configuration : 

<details>
<pre>

options {
	directory "/var/bind";

	// Specify a list of CIDR masks which should be allowed to issue recursive
	// queries to the DNS server. Do NOT specify 0.0.0.0/0 here; see above.
	allow-recursion {
		127.0.0.1;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
	};

	// If you want this resolver to itself resolve via means of another recursive
	// resolver, uncomment this block and specify the IP addresses of the desired
	// upstream resolvers.
	//forwarders {
	//	123.123.123.123;
	//	123.123.123.123;
	//};

	// By default the resolver will attempt to perform recursive resolution itself
	// if the forwarders are unavailable. If you want this resolver to fail outright
	// if the upstream resolvers are unavailable, uncomment this directive.
	//forward only;

	// Configure the IPs to listen on here.
	listen-on { 127.0.0.1; };
	listen-on port 53 {any;}; 
	listen-on-v6 { none; };

	// If you have problems and are behind a firewall:
	//query-source address * port 53;

	pid-file "/var/run/named/named.pid";

	// Removing this block will cause BIND to revert to its default behaviour
	// of allowing zone transfers to any host (!). There is no need to allow zone
	// transfers when operating as a recursive resolver.
	allow-transfer { none; };
	dnssec-validation no; 
   	dnssec-enable no;
};

// Briefly, a zone which has been declared delegation-only will be effectively
// limited to containing NS RRs for subdomains, but no actual data beyond its
// own apex (for example, its SOA RR and apex NS RRset). This can be used to
// filter out "wildcard" or "synthesized" data from NAT boxes or from
// authoritative name servers whose undelegated (in-zone) data is of no
// interest.
// See http://www.isc.org/products/BIND/delegation-only.html for more info

//zone "COM" { type delegation-only; };
//zone "NET" { type delegation-only; };

zone "." IN {
	type hint;
	file "named.ca";
};

zone "localhost" IN {
	type master;
	file "pri/localhost.zone";
	allow-update { none; };
	notify no;
};

zone "127.in-addr.arpa" IN {
	type master;
	file "pri/127.zone";
	allow-update { none; };
	notify no;
};

// ZONE INTERNE ==> Envoie requete au SOA
zone "l2-1.ephec-ti.be" {
	type forward;
	forwarders {172.16.0.2;};
	forward only;
};

// ZONE REVERSE ==> Envoie la requete inverse au SOA  
zone "0.16.172.in-addr.arpa" {                                                                  
        type forward;                                                                   
        forwarders {172.16.0.2;};                                                      
        forward only;                                                                   
}; 

</pre>
</details> 


### Troubleshooting

**COMMANDES**

1. Utilisation de la commande `dig`.
   > Permet de faire des requêtes DNS à un résolveur DNS.
2. Utilisation de la commande `nmap`
   > Permet de vérifier les ports ouverts.
3. Utilisation de la commande `ping`
   > Permet de vérifier la disponibilité d'un hôte.
4. Utilisation de l'outil [MX Toolbox](http://mxtoolbox.com)
   > Permet de vérifier le bon fonctionnement du service DNS.


**VERIFICATION DE LA SYNTAXE DES FICHIERS**

#### 1. Afin de vérifier que les fichiers de zones sont bien rédigés et sans faute, veuillez utiliser la commande
```shell
bind# named-checkzone nomDuFichierDeZone nomDuFichierDeZone
``` 
Dans le cas où il n'y pas de faute sur le fichier vous obtenez un OK :
```shell
bind# sudo named-checkzone l2-1.ephec-ti.be l2-1.ephec-ti.be 
zone l2-1.ephec-ti.be/IN: loaded serial 2001062501
OK
``` 
#### 2. Afin de vérifier que les fichiers de configuration sont bien rédigés et sans faute, veuillez utiliser la commande
```shell
bind# named-checkconf nomDuFichierDeConfiguration
``` 
Dans le cas où il n'y pas de faute sur le fichier, vous n'obtenez rien. Dans le cas contraire, vous obtiendrez une ligne indiquant où se situe la faute.

**CONSULTATION DES LOGS**

En cas de dysfonctionnement, n'hésitez pas à consulter le fichier `var/log/syslog`.

### ERREURS FRÉQUENTES

Plusieurs erreurs peuvent provoquer que notre service DNS ne marche pas / plus, voici une liste non-exhaustive.

<details>

1. En utilisant un firewall, celui-ci bloque automatiquement le port 53. 
    > Une bonne configuration du firewall est requise.
2. Mauvaise configuration des fichiers de zones
    > Lisez attentivement la section 'Troubleshooting'

</details>


# Analyse de sécurité

## Identification des risques

On retrouve plusieurs attaques contre les serveurs DNS : le **DNS ID spoofing** (usurpation DNS), **le DNS cache poisonning** (empoisonnement du cache) et les **déni de service** (DoS).
 
Le **spoofing** consiste à récupérer le numéro d’identification d’une requête DNS soit en écoutant le réseau ou en utilisant une faille sur le serveur permettant la prédiction de ce numéro. Avec ce numéro, l’usurpateur va répondre à la requête du client DNS en faussant la réponse. Cela causera le fait que le client utilisera l’IP du pirate.
 
Le **cache poisonning** est le fait de faire croire à un serveur DNS qu’il reçoit une réponse valide à une requête qu’il effectue, alors qu’elle est frauduleuse. Cette attaque permet notamment la redirection d’un utilisateur vers un faux site ou une application malveillante.

Le **déni de service** consiste à inonder le serveur de requêtes afin de le rendre inefficace. De ce fait, les autres utilisateurs ne pourront l'utiliser. 
 
## Contre-mesures possibles pour sécuriser le service 

La sécurisation d’un serveur DNS, passe essentiellement par le paramétrage des restrictions/autorisations des requêtes client, concernant le transfert de zone. Ceci nous évitera d'avoir des requêtes de n'importe quel client venant de n'importe quel réseau. 

Afin d'empêcher un pirate d'obtenir des informations sur notre version de Bind et en connaître les failles, il est nécessaire de masquer celle-ci.

Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones.

## Justification et contre-mesures mises en place

Nous avons donc mis en place l'autorisation des requêtes venant d'une liste de réseaux/sous-réseaux afin de n'accepter que les requêtes propres à l'entreprise. Nous devons donc modifier le fichier **named.conf.options** avec la commande : 
``` 
allow-query {
		127.0.0.1;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
};
``` 
Nous avons également choisi de cacher la version de Bind afin d'empêcher les éventuels pirates à trouver les failles. Pour connaître la version de Bind, il faut utiliser la commande ```named -v```. Il suffira de modifier également le fichier **named.conf.options** avec la commande : 
```
version "Inconnu";
```
 
 
_Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones. On modifie également le fichier **named.conf.options** :_
``` 
allow-transfer { none; };
```



