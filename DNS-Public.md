# Analyse du service

## Besoins techniques

## Solutions possibles

## Etapes de configuration


# Guide de maintenance
### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans le répertoire [SOA-INTERNE](https://github.com/clementinesacre/AdminReseauxII/tree/main/SOA-INTERNE) et [RESOLVER](https://github.com/clementinesacre/AdminReseauxII/tree/main/RESOLVER) .

Ils sont organisés de la manière suivante : 
* Les fichiers de configurations du **_SOA-INTERNE_** se retrouvent dans le répertoire **_SOA-INTERNE_**.
   1. Le fichier named.conf.options contient la configuration générale du **_SOA-INTERNE_**.
   2. Le fichier named.conf.default-zones contient les zones correspondantes au **_SOA-INTERNE_**.
   3. Un répertoire **_MASTER_** qui contient les fichiers des zones (zone INTERNE et la zone REVERSE associée).
* Les fichiers de configurations du **_RESOLVER_** se retrouvent dans le répertoire **_RESOLVER_**.
   1. Le fichier named.conf qui contient la configuration générale du **_RESOLVER_**

#### Fichiers pour SOA-INTERNE
Le SOA-INTERNE contient d'abord un premier fichier `named.conf.options` et il contient un certain nombre de directives permettant de définir des options de configuration globales pour le serveur. 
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

Puis, nous avons crée la zone inverse appelé `0.16.172.in-addr.arpa`.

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

### Troubleshooting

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


# Analyse de sécurité