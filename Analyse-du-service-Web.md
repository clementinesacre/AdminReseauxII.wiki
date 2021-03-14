# Besoins techniques
## Cahier des charges

“La vente des produits s’effectue uniquement en B2B (revendeurs). La gestion des contacts clients, des commandes, des stocks et l’organisation de la production est gérée par un outil ERP Web uniquement accessible sur le réseau interne. L’entreprise dispose également d’un portail Web public présentant ses produits (www.woodytoys.be), et d’un site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be). Le code source de ces trois sites est préexistant, il s’agit d’un site statique en HTML/CSS pour le site vitrine, et de sites dynamiques en PHP/MySQL pour l’ERP et le site de vente en ligne.”

## Demandes fonctionnelles

* Mise en place d'une base de données MySQL
* Mise en place s'un serveur web et d'une application générant les pages web (PHP)
* Mise en place du site b2b.woodytoys.be
* Mise en place du site www.woodytoys.be
* Intranet géré par le ERP web _(création d'un site intranet?)_

# Solutions possibles
Parmi les nombreux serveurs web existants on retrouve Apache, NGINX et Lighthttpd : 
| Apache  | NGINX | LightTPD |
| :--------------- | :--------------- | :--------------- |
| + Très populaire  | + Léger | + Léger |
| Aligné à gauche  | + Polyvalent | + Polyvalent  |
| Aligné à gauche  | + Facilement configurable |+ Facilement configurable |
| Aligné à gauche  | + Rapide | + Monothread (peu de consommation de mémoire) |
| | + beaucoup de documentation | + Utilisé par Youtube et Wikipedia |
# Solution choisie + détails
# Etapes de configuration