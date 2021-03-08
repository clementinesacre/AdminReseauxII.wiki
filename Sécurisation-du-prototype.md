Afin de sécuriser nos 3 VPS et empêcher toute intrusion, nous y avons installer **fail2ban** et **ufw**.

## Fail2Ban

Fail2ban est une application qui analyse les logs des différents services. Fail2ban va chercher des tentatives répétées de connexions infructueuses dans les fichiers journaux et procéder à un bannissement en ajoutant une règle au pare-feu en bannissant l'IP de la source. 

Nous avons décider pour faciliter la tache, de créer un script shell que nous exécuterons par la suite : 
```
#CONFIGURATION F2B
printf "\033[1;31mInstallation de fail2ban\033[0m"
printf "\n"
sudo apt-get install fail2ban // Installation de fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local //il est préférable de réaliser la configuration dans jail.local et ne pas toucher au fichier jail.conf
sleep 1

printf "\033[1;34mExecution de fail2ban\033[0m"
printf "\n"
sudo systemctl enable fail2ban // Créer le démarrage automatique 
sudo systemctl start fail2ban

printf "\033[1;32mVérification du status\033[0m"
printf "\n"
sudo fail2ban-client status // Voir si le jail est actif et quels jails sont traités
```
Il suffit ensuite d'utiliser la commande ``` sudo ./f2b.sh ``` pour exécuter le script, l'installation est alors finie.

## UFW



```
# CONFIGURATION UFW
printf "Installation ufw\033[1;31m"
printf "\n"
sudo apt-get install ufw
sudo ufw status
sudo ufw default deny incoming
sudo ufw default allow outgoing
printf "Finalisation étapes de base\033[1;31m"
printf "\n"
printf "\n"

printf "Permission des ports\033[1;34m"
printf "\n"
sudo ufw allow 22
printf "SSH\033[1;32m"
printf "\n"
sudo ufw allow 443
printf "HTTPS\033[1;32m"
printf "\n"
sudo ufw allow 53
printf "DNS\033[1;32m"
printf "\n"
sudo ufw allow 25
printf "SMTP\033[1;32m"
printf "\n"
sudo ufw allow 143
printf "IMAP2\033[1;32m"
printf "\n"
sudo ufw allow 220
printf "IMAP3\033[1;32m"
printf "\n"
sudo ufw allow 993
printf "IMAPS\033[1;32m"
printf "\n"

sleep 1
printf "Installation faite\033[1;32m"
printf "\n"

printf "Interdiction de HTTP\033[1;31m"
printf "\n"
sudo ufw deny http

sleep 1

printf "Autorisation du UFW"
printf "\n"
sudo ufw enable

printf "Affichage du status UFW\033[1;36m"
printf "\n"
sudo ufw status
```
Il suffit ensuite d'utiliser la commande ``` sudo ./ufw.sh ``` pour exécuter le script, l'installation est alors finie.