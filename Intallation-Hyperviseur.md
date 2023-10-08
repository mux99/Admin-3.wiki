## VMWare
### Créer la machine
<details>
<summary>1. Cliquer sur <em>Create a new virtual machine</em> dans le logiciel VMware</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/75c0cff3-e111-42b6-98f5-9a105cdfdc1f)
</details>
<details>
<summary>2. Sélectionner l'image en cliquant sur <em>use **iso** image</em> et en parcourant vos dossiers avec <em>Browse</em></summary>

Une "image" est une copie virtuelle d'un système d'exploitation ou d'une machine virtuelle. Les hyperviseurs sont des logiciels qui permettent de créer et de gérer des machines virtuelles (VM) sur un serveur physique. Une image pour un hyperviseur est un modèle à partir duquel vous pouvez créer des machines virtuelles.

De nombreuses organisations fournissent des images pour différents systèmes d'exploitation et hyperviseurs. Il est possible de les télécharger gratuitement depuis les sites Web officiels ou les référentiels de l'hyperviseur que vous utilisez.

![image](https://github.com/mux99/Admin-3/assets/92318644/d2b4f675-3fb8-4d01-ab96-585dabab5694)
</details>

<details>
<summary>3. Sélectionner <em>other</em> comme système d'exploitation</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/89997023-8872-4053-8253-323d95371dfa)
</details>
<details>
<summary>4. Nommer la machine virtuelle et choisir son emplacement</summary></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/e1ac717f-c745-4cb2-b1a2-a62389a16ab5)
</details>

<details>
<summary>5. Renseigner le stockage recommandé et sélectionner <em>split virtual disk into multiple files</em>pour déplacer la machine si besoin.</summary></summary>

La taille du stockage que vous choisissez dépendra de vos besoins. Il est nécessaire de les planifier pour éviter de futurs problèmes de manque d'espace disque. Il est tout de même possible d'agrandir le stockage de votre VM ultérieurement si nécessaire, mais garder à l'esprit que cela engendrera un redimensionnement du stockage virtuel et du temps d'arrêt potentiel

Il est demandé de choisir une taille conséquente de 142 Go au vu de notre utilisation(faire tourner plusieurs VM sur une VM).

![image](https://github.com/mux99/Admin-3/assets/92318644/73aa34ac-ce86-4107-b387-880cd7f1ea63)
</details>

<details>
<summary>6. Cliquer sur <em>customize hardware</em>pour attribuer différents coeurs et d'autres paramètres la machine.</summary></summary>

Dans notre cas nous avons besoin de 2 coeurs et 4GO de RAMpour cette machine.
![image](https://github.com/mux99/Admin-3/assets/92318644/987d226e-04c8-4c86-807b-5ac587147c4c)
</details>

<details>
<summary>7. Ajouter un disque de 48GO pour l'hyperviseur</summary></summary>

- Cliquer sur <em>add</em> en bas a gauche

![image](https://github.com/mux99/Admin-3/assets/92318644/e2d269d3-6181-43fe-be65-a1367d98308c)

- Sélectionner <em>Hard disk</em> et le type par défaut
- Ensuite <em>Create a virtual disk</em>
- Split les fichiers et cliquer sur <em>Finish</em>

![image](https://github.com/mux99/Admin-3/assets/92318644/593a55b5-1887-422d-b4c8-b554a8b13cd4)

</details>

### Passer en mode static
<details>
<summary>1. Sélectionner le paramètre <em>configure network management</em> dans les options avec <em>F2</em>.</summary></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/a194a813-4850-4032-9c7f-ec253f2bf2e4)
</details>

<details>
<summary>2. Passer en mode <em>Static ipv4 address</em> en sélectionner l'option correspondante.</summary></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/be0a845d-9798-41cf-bbc7-40cecd049475)
</details>


### Lancer l'hyperviseur
- Cliquer simplement sur <em>power on</em>

### Configurer ses paramètres

### Se connecter à l'interface
<details>
<summary>1. Se connecter à l'url <em>To manage this host...<.em>.</summary></summary>

Dans notre cas l'url ici est <em>https://172.16.66.129</em>
![image](https://github.com/mux99/Admin-3/assets/92318644/58b38cb0-61f3-4f18-9df6-63c00b325ccc)
</details>
<details>
<summary>2. Enter son <em>Username</em> et son <em>Password</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/dccb1bf0-efe6-4e34-b627-b777e8d5f668)
</details>

note: <em>Vérifier que votre vmware esxi est en mode bridged</em>

### Logs
<details>
<summary>1. S'authentifier avec <em>Login Name</em> et <em>Password</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/9612f8c4-459f-4edd-b60e-3923e4b9b060)
</details>
<details>
<summary>1. S'authentifier avec <em>Login Name</em> et <em>Password</em> et ensuite cliquer sur <em>F2</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/9612f8c4-459f-4edd-b60e-3923e4b9b060)
</details>
<details>
<summary>2.Naviguer sur l'interface de paramètrage et descendre jusqu'a la section <em>View system Logs</em> ensuite taper enter</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/9612f8c4-459f-4edd-b60e-3923e4b9b060)
</details>