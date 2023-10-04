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