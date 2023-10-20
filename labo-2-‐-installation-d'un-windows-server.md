## consignes moodle (à delete après): 

La première étape consiste à installer votre serveur Windows sur votre ESXi. Créez une
machine virtuelle en lui attribuant 2 coeurs, 2Go de RAM, 50Go de disque, et commencez
l’installation sur base de l’ISO disponible sur dans le datastore ISO (fichier
SERVER_EVAL_x64FRE_en-us.iso).
Lors de l’installation, choisissez la version Standard de Windows Server avec l’option
“Desktop Experience” pour pouvoir bénéficier d’une interface graphique dans le cadre du
labo. En production, la version “Core” sans interface graphique est privilégiée. En règle
général, un serveur sera configuré avec un minimum d’éléments pour diminuer la surface
d’attaque (nombre de vulnérabilités possibles).
Une fois le système installé, effectuez les étapes suivantes :
- Installer les VMWare Tools pour faciliter l’intégration
- Changer le nom de votre serveur en choississant une convention de nommage
cohérente.
- Configurer le bon fuseau horaire
- Configurer votre serveur avec un adressage IP statique dans le subnet de vos VMs
(à vous de gérer l’adressage de ce subnet).
- Configurer les rôles que votre serveur va tenir, et les “features” (consoles de gestion)
qui vont avec :
- Active Directory Domain Service
- DNS
- DHCP
- File Sharing
- Promouvoir votre serveur en tant que Domain Controller, en choisissant un nom de
domaine dans le TLD .lab. Vous trouverez des détails sur cette partie dans le
document de Mr. Batugowski sur l’Active Directory, disponible sur Moodle.
- Redémarrez votre serveur
- Vérifiez l’installation avec les commandes “dcdiag” et “dcdiag /test:DNS” dans l’invite
de commandes.
- Nous vous invitons à explorer les différentes consoles et à voir ce qu’il est possible
de faire avec (par ex. la console DNS ou 