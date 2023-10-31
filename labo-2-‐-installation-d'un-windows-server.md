## Créer la machine windows-server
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