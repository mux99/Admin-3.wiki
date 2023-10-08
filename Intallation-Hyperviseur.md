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
<summary>6. Cliquer sur <em>customize hardware</em>pour attribuer différents cœurs et d'autres paramètres la machine.</summary></summary>

Dans notre cas nous avons besoin de 2 cœurs et 4GO de RAM pour cette machine.
Le nombre de cœurs alloué lors de la création d'une VM, détermine le nombre de cœurs de processeur virtuels que l'on attribue à cette VM. Chaque cœur représente une unité de calcul dans le processeur de la machine virtuelle. La sélection du nombre de cœurs détermine la quantité de puissance de calcul que la VM peut utiliser pour exécuter des tâches. Ce nombres impactera ses performances, toutefois donner trop de cœurs est une mauvaise idée car cela crée un surprovisionnement qui impact les performances globales du système en plus d'un utilisation inefficace des ressources.

Une VM exécutant des tâches intensives en termes de calcul, comme l'analyse de données ou la virtualisation d'applications gourmandes en ressources, peut bénéficier de plusieurs cœurs. En revanche, une VM exécutant des tâches légères, comme un serveur Web simple, peut ne nécessiter qu'un seul cœur.

La quantité de RAM est également un choix important, La quantité de RAM attribuée à une VM a un impact direct sur ses performances. Plus une VM dispose de RAM, plus elle peut gérer de charges de travail et d'applications simultanées sans subir de ralentissement. Si trop peu de RAM est alloué à une VM, elle peut devenir lente et inefficace.

Tout comme avec les cœurs de CPU, il est important de ne pas surprovisionner la RAM. Si on attribue plus de RAM que nécessaire à une VM, on risque de gaspiller des ressources et de rendre moins de RAM disponible pour d'autres VM sur le même hôte.

Il est important de comprendre quel travail que la VM exécutera. Est-ce une application gourmande en mémoire, une base de données, un serveur web, une machine virtuelle de bureau (VDI), …
Identifiez les exigences minimales et recommandées en matière de RAM pour le système d'exploitation et les applications que vous allez exécuter dans la VM. N'hésitez pas à aller voir les recommandations du fournisseur du logiciel pour vous faire une idée des exigences techniques.

Prévoyez une marge. Un projet a tendance à évoluer et demander plus de ressources, il est donc judicieux de laisser un certains nombres de ressources disponibles pour les attribuer ultérieurement.

Il vous sera possible d'augmenter la taille de la RAM si nécessaire. En fonction de votre hyperviseur, il sera peut-être obligatoire d'arrêter et redémarrer votre VM si il n'est pas possible de modifier la RAM à chaud.    
![image](https://github.com/mux99/Admin-3/assets/92318644/987d226e-04c8-4c86-807b-5ac587147c4c)
</details>

<details>
<summary>7. Ajouter un disque de 48GO pour l'hyperviseur</summary></summary>

- Cliquer sur <em>add</em> en bas a gauche

Ce disque sera alloué aux VM, permettant d'isoler les données et les sauvegarder sur un disque à part.

Un disque supplémentaire peut être utile pour créer un environnement de test isolé, où vous pouvez déployer de nouvelles VM sans affecter les autres.

![image](https://github.com/mux99/Admin-3/assets/92318644/e2d269d3-6181-43fe-be65-a1367d98308c)

- Sélectionner <em>Hard disk</em> et le type par défaut
- Ensuite <em>Create a virtual disk</em>
- Split les fichiers et cliquer sur <em>Finish</em>

![image](https://github.com/mux99/Admin-3/assets/92318644/593a55b5-1887-422d-b4c8-b554a8b13cd4)

</details>

### Passer en mode Static
<details>
<summary>1. Sélectionner le paramètre <em>configure network management</em> dans les options avec <em>F2</em>.</summary></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/a194a813-4850-4032-9c7f-ec253f2bf2e4)
</details>

<details>
<summary>2. Passer en mode <em>Static ipv4 address</em> en sélectionner l'option correspondante.</summary></summary>

Une adresse IP statique reste constante, ce qui signifie que les autres dispositifs du réseau savent toujours où trouver votre machine. 

Les serveurs, tels que les serveurs Web, les bases de données, les serveurs de messagerie, etc., sont souvent configurés avec des adresses IP statiques pour garantir que les clients puissent toujours les atteindre à la même adresse.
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

note: <em>Vérifier que votre vmware existe est en mode bridged</em>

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
<summary>2.Naviguer sur l'interface de paramétrage et descendre jusqu'à la section <em>View system Logs</em> ensuite taper enter</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/9612f8c4-459f-4edd-b60e-3923e4b9b060)
</details>