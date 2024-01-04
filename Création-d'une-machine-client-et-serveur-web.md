## Configuration utilisateur/réseau
### sudo user
1. Passer en utilisateur root avec la commande: ``su -``
2. Taper ``sudo visudo`` et ajouter la ligne ``user ALL=(ALL:ALL) ALL``

### configuration internet
1. Ajouter la ligne ``net.ipv4.ip_forward = 1`` dans le fichier ``/etc/sysctl.conf``
Si cette ligne existe déjà avec la valeur mise a ‘0’, changez la valeur.
2. Lancez la commande ``sysctl -p /etc/sysctl.conf``
3. Redémarrez le service ``network service network restart``

## Configuration des paquets
### Web
### Client

Pour que la première machine virtuelle puisse servir de client, il faut installer des packages tels que :

curl : Pour effectuer des requêtes HTTP, HTTPS, FTP et d'autres protocoles réseau.
wget : Pour télécharger des fichiers depuis des serveurs via HTTP, HTTPS, et FTP.
net-tools : Pour des outils réseau tels que ping, ifconfig, etc.

Pour la seconde machine virtuelle qui agira en tant que serveur web, les packages appropriés peuvent inclure :

httpd : Le serveur web Apache HTTP pour héberger des sites web.
php : Si des scripts PHP doivent être exécutés sur le serveur web.
mysql-server ou mariadb-server : Si vous avez besoin d'une base de données pour le serveur web.
Ces packages peuvent être installés sur CentOS 7 en utilisant l'outil de gestion de paquets yum.