A REFAIRE, CES CONFIGURATIONS S'APPLIQUENT POUR LE RESOLVEUR ET DNS INTERNE, PAS LE DNS PUBLIC

# Documentation

## Fichiers de configuration

### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans le répertoire [SOA-INTERNE](https://github.com/clementinesacre/AdminReseauxII/tree/main/SOA-INTERNE) et [RESOLVER](https://github.com/clementinesacre/AdminReseauxII/tree/main/RESOLVER) .

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_SOA-INTERNE_** se retrouvent dans le répertoire **_SOA-INTERNE_**.
   1. Le fichier named.conf.options contient la configuration générale du **_SOA-INTERNE_**.
   2. Le fichier named.conf.local contient les zones correspondantes au **_SOA-INTERNE_**.
   3. Un répertoire **_MASTER_** qui contient les fichiers des zones (zone INTERNE et la zone REVERSE associée).
* Les fichiers de configuration du **_RESOLVER_** se retrouvent dans le répertoire **_RESOLVER_**.
   1. Le fichier named.conf qui contient la configuration générale du **_RESOLVER_**

#### Fichiers pour SOA-INTERNE
Le SOA-INTERNE contient d'abord un premier fichier `named.conf.options` et il contient un certain nombre de directives permettant de définir des options de configuration globale pour le serveur. 

Dans `named.conf.options` modifier les lignes suivantes : 
<details>
<pre>	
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

Puis après tous cela, on lance le service bind :

```shell
bind# named -g
```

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

Dans `named.conf`, dans la section "options" modifier les lignes suivantes :
<details>
<pre>

	allow-recursion {
		127.0.0.1;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
	};

	listen-on { 127.0.0.1; };
	listen-on port 53 {any;}; 
	listen-on-v6 { none; };
</pre>
</details>

Dans `named.conf`, APRES la section "options" il faut ajouter les lignes suivantes :

<details>
<pre>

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

## Guide de maintenance

Pour ajouter un nouveau sous-réseau : 
  > Il faut modifier le `named.conf.options` du SOA-INTERNE et ajouter l'adresse du sous-réseau dans le allow-query. 
  > Dans le cas du RESOLVER, il faut modifier le `named.conf` et ajouter l'adresse du sous-réseau dans le `allow-recursion`.

## Troubleshooting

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