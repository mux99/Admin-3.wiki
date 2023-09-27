## Client
### sudo user
1. Passer en utilisateur root avec la commande: ``su -``
2. Taper ``sudo visudo`` et ajouter la ligne ``user ALL=(ALL:ALL) ALL``

### configuration ethernet
1. taper ``vi /etc/sysconfig/network-scripts/ifcfg-ens192``
2. Changer l'option ``ONBOOT=no`` en ``ONBOOT=yes``
3. ensuite redémarrer le service ``systemctl restart network``

### Installation des packages


## Web
### Installation des packages