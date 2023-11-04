## Créer la machine windows-server
Nous allons créer une machine virtuelle Windows Server. Cela permet d'établir un serveur Windows pour diverses applications et services.

<details>
<summary>1. Aller dans <em>Machines virtuelles</em> et ensuite <em>créer une machine virtuelle</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/49a0e93f-240f-4c53-a852-981e582ca51f)

</details>

<details>
<summary>2. Attribuer un nom au serveur windows (ici windows-serv simplement) et sélectionner la compatibilité et le système correspondant</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/864cd60c-20a6-41a3-bc47-c6bb2ff2acda)
</details>

<details>
<summary>3. Sélectionner le stoackage <em>NAS-storage</em> de 150GO </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/0086dc89-aee4-45eb-82e6-9c93fc7d2bf1)
</details>

<details>
<summary>4. attribuer 2 coeurs, 2Go de RAM, 50Go de disque, sélectionner l’ISO disponible sur dans le datastore ISO (fichier
SERVER_EVAL_x64FRE_en-us.iso) -> pour cela, dans lecteur dvd selectionner iso et choisir celle-ci. Ensuite <em>Terminer</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/85131f44-cb66-41bc-860a-4cadbc11d2ae)
![image](https://github.com/mux99/Admin-3/assets/92318644/f4a2d354-1330-4d60-b3af-e12b58531b7d)

</details>

## Configuration Windows
Cette étape consiste à configurer les paramètres initiaux du système d'exploitation de la machine virtuelle Windows Server, comme la langue et le type de système et autre. Cette configuration assure que le serveur est prêt à être utilisé de manière personnalisée.

<details>
<summary>1. Sélectionner le clavier/language d'installation</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/2f46fb5a-8c3b-4652-9d86-6319d860865d)

</details>

<details>
<summary>2. Choisir la version Windows Server 2020 Standart Evaluation Desktop Experience (x64) et faire une installation Custom (<em>Custom: Install Microsoft Serer Operating System only</em> </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/c4ec1c87-8783-4f19-a150-88d7caac18d9)

<em>Custom: Install Microsoft Serer Operating System only</em>

![image](https://github.com/mux99/Admin-3/assets/92318644/dd2d21ad-95c0-4184-bb3c-3f93f08b2532)

</details>

<details>
<summary>3. Sélectionner le disque de 50GO</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/66467bc6-b0d2-4189-ac3f-c8ef619322f9)
</details>

<details>
<summary> Patienter </summary>
</details>

## Configurer le serveur local
### Ouvrir la machine (connexion)
Il est parfois compliqué de se connecter a sa machine windows, pour cause le problème "Ctrl-Alt-Suppr". Il y'a deux solutions : 
<details>
<summary>1. Cliquer sur <em>SE invité</em> -> <em>Envoyer des touches</em> -> et sélectionner l'action Ctrl-Alt-Suppr</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/00f5b070-6979-46a5-92f3-b08a591e877f)

</details>

<details>
<summary>2. Cliquer sur <em>Console</em> et sélectionner l'option d'ouverture avec Vmware sur votre PC</summary>

</details>

### Configuration du serveur local (basique)
Dans cette section, nous ajustons le fuseau horaire pour une heure précise et installons les VMware Tools pour des performances optimales de la machine virtuelle.

<details>
<summary>1. Cliquer sur <em>Configure this local server</em> et renommer le serveur logiquement a l'emplacement de la déscription + l'option <em>Change</em>.</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/e804f39e-5f52-43c0-b1da-2cfbc569aa14)

</details>

<details>
<summary>2. Changer le fuseau horaire (Time zone) </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/014b9ec4-53ae-4114-8451-6cd383e136d7)

![image](https://github.com/mux99/Admin-3/assets/92318644/f6767f81-3663-42cf-8dcc-90791d311ebc)


</details>

<details>
<summary>3. Changer le fuseau horaire - option 2. Lancer <em>timedate.cpl</em> en admin pour régler les soucis de droits admin</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/7f51f257-567d-43d7-bc59-1ca69cea11a0)


</details>

<details>
<summary>4. Installer VMware Tools depuis la console -> <em>SE invité</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/cbf18c74-6f5b-4ab2-a696-0b127806472e)


</details>

### Configuration du serveur local (IP, Roles et features)
Nous configurons l'adresse IP du serveur pour une connectivité réseau et ajoutons des rôles et fonctionnalités, tels que Active Directory, DHCP, DNS, et d'autres, pour étendre les capacités du serveur en fonction des besoins spécifiques.

<details>
<summary>1. Définir l'addresse ip du serveur dans les propriétés ipv4 du port ethernet correspondant</summary>
Rendez-vous dans les paramètres de votre machine virtuelle et sélectionnez "Network & Internet"
Cliquez ensuite sur "change adapter connection"

![ipv4](https://github.com/mux99/Admin-3/assets/71373002/6b8a0ab1-bf93-4d4b-9147-95ebc6268947)

Sélectionner le port souhaité en faisant un clic droit (dans notre cas, sur Ethernet0) puis cliquez sur "properties"

![ipv42](https://github.com/mux99/Admin-3/assets/71373002/a09f511f-e6cd-4527-ad22-fb064736cbf2)

Dans la liste déroulante, sélectionnez "Internet Protocol Version 4(TCP/IPv4)" puis cliquez sur "properties"

![ipv43](https://github.com/mux99/Admin-3/assets/71373002/835da106-7302-4c2d-98a9-d32027abc2e9)

Définissez ensuite l'adresse IP voulue en cochant "Use the following IP address"
Dans notre cas, nous sommes dans le vlan 223 donc notre adresse doit commencer par 172.31.223.XXX, où XXX peuvent prendre les valeurs souhaités. Attention à ne pas attribuer deux fois la même adresse IP avec une autre de vos machines

![ipv44](https://github.com/mux99/Admin-3/assets/71373002/e194c98e-fff8-490b-b144-4dfe5c8e06ab)


</details>

<details>
<summary>2. Cliquer sur <em>Add Roles and Features</em> et sélectionner <em>Role-based or feature-based installation</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/39a109fd-bccc-4847-82d8-5edf9e764a96)



![image](https://github.com/mux99/Admin-3/assets/92318644/f28db026-e711-49d1-ad46-f379371139d7)

</details>

<details>
<summary>3. Sélectionner le serveur</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/ee3888f9-5269-4310-ac1c-5064f31be128)

</details>

<details>
<summary>4. Sélectionner les roles <em>Active Directory Domain Service</em> - <em>DHCP Server</em> - <em>DNS Server</em>  - <em>File and Storage Services</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/89a0ae32-2930-4f99-a5e0-0f9433271850)

Le dashboard après ajout: 

![image](https://github.com/mux99/Admin-3/assets/92318644/40bea6ff-34da-4d55-a1a7-ba016b2c4957)

</details>

<details>
<summary>5. Cliquer sur <em>Promote this serer to a domain controller</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/ea850f0f-4048-44a7-84d9-b0f45597ce9e)

</details>

<details>
<summary>6. Configurer l'active directory (voir plus)</summary>

Ajouter une nouvelle "foret" si pas encore créer et sépcifier un domain name

![image](https://github.com/mux99/Admin-3/assets/92318644/7a51fafb-9572-458c-97d5-d79ae8a63807)

Laisser le Netbios domain name par défaut

![image](https://github.com/mux99/Admin-3/assets/92318644/de2cbcf9-b9a8-49a1-9a5e-a95c287c1bae)

Spécifier la localtisation des database, ici rien a changer on laisse par défaut

![image](https://github.com/mux99/Admin-3/assets/92318644/7d34ab1f-4ec2-4a4c-9cea-38ef0b6c5cd8)

Utiliser le user credential par défaut

![image](https://github.com/mux99/Admin-3/assets/92318644/35c212fa-e6d3-4c1f-bc05-9cbb3c418e67)

</details>

<details>
<summary>7. Lancer l'active Directory Users and Computers app</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/b2e887c2-1b92-4f08-af4b-811139c1be1b)

</details>

## Auteur
Auteurs : Simon Moers, Julien Meire