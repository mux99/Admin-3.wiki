## consignes moodle (à delete après): 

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