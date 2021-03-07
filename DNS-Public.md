# Analyse du service

## Besoins techniques

## Solutions possibles

## Etapes de configuration


# Guide de maintenance
### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent ici (lien vers répertoire).

Ils sont organisés de la manière suivante : 
* Les fichiers de configurations du **_SOA-INTERNE_** se retrouvent dans le répertoire **_SOA-INTERNE_**.
   1. Le fichier named.conf.options contient la configuration générale du **_SOA-INTERNE_**.
   2. Le fichier named.conf.default-zones contient les zones correspondantes au **_SOA-INTERNE_**.
   3. Un répertoire **_MASTER_** qui contient les fichiers des zones (zone INTERNE et la zone REVERSE associée).
* Les fichiers de configurations du **_RESOLVER_** se retrouvent dans le répertoire **_RESOLVER_**.
   1. Le fichier named.conf qui contient la configuration générale du **_RESOLVER_**

#### Fichiers pour SOA-INTERNE
Le SOA-INTERNE contient d'abord un premier fichier `named.conf.options` qui a été modifié comme suit : 
<details>
```shell
options {
	directory "/var/cache/bind";

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	// If your ISP provided one or more IP addresses for stable 
	// nameservers, you probably want to use them as forwarders.  
	// Uncomment the following block, and insert the addresses replacing 
	// the all-0's placeholder.

	// forwarders {
	// 	0.0.0.0;
	// };

	//========================================================================
	// If BIND logs error messages about the root key being expired,
	// you will need to update your keys.  See https://www.isc.org/bind-keys
	//========================================================================
	dnssec-validation auto;
	

	      listen-on-v6 { any; };
        listen-on { any; };

      
        recursion no;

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
``` 
</details>

Puis, il contient un autre fichier `named.conf.local` qui permet de déclarer les nouvelles zones pour lesquelles le serveur fait autorité.

<details>
``` shell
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