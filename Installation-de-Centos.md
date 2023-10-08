### Créer un stockage
<details>
<summary>1. Depuis l'interface aller dans <em>Stockage</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/51c02a48-13ff-4622-b4e0-95dd4fec1f20)
</details>
<details>
<summary>2. <em>Nouvelle banque de données</em> et sélectionner <em>Créer une banque de données VMFS</em></summary>

Une banque de données dans une VM fait référence à une base de données ou à un système de gestion de base de données (SGBD) qui est exécuté à l'intérieur de la VM. Une base de données est un système logiciel conçu pour stocker, organiser et gérer efficacement des données structurées.

VMFS est l'acronyme de "Virtual Machine File System". C'est un système de fichiers spécialement conçu pour stocker des fichiers de machines virtuelles dans les environnements de virtualisation VMware. Ils sont utilisés pour gérer et stocker les fichiers de machines virtuelles, y compris les fichiers de configuration, les disques virtuels et les fichiers de snapshot.
![image](https://github.com/mux99/Admin-3/assets/92318644/d8f6aa6c-1ca0-4826-87a4-838a5b811549)
</details>
<details>
<summary>3. Entrer le nom et sélectionner le disque créer auparavant ensuite <em>suivant</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/6c3f0479-f597-4dbf-a3d3-057700d5aeeb)
</details>

<details>
<summary>4. Sélectionner les options de partitionnement par défaut ensuite <em>suivant</em> et <em>Terminer</em></summary>

Le partitionnement d'un disque dans une VM consiste à diviser le disque virtuel de la VM en plusieurs partitions logiques ou volumes de stockage distincts. Chaque partition fonctionne comme une unité de stockage séparée, avec son propre système de fichiers, son espace de stockage dédié et ses propres paramètres de montage.

En partitionnant un disque, on isole différentes catégories de données dans des partitions distinctes. Par exemple, vous pouvez avoir une partition pour le système d'exploitation, une autre pour les données de l'application, et une troisième pour les fichiers journaux.

![image](https://github.com/mux99/Admin-3/assets/92318644/6193e435-861a-4493-8d14-6ec12e0965c9)
</details>

<details>
<summary>5. Upload l'iso de la future machine virtuelle dans un dossier nommé<em>ISO</em></summary>
</details>

### Créer une machine virtuelle dans ESXI
<details>
<summary>1. Dans la section machines virtuelles <em>Créer/Enregistrer une machine virtuelle</em></summary>
 
![image](https://github.com/mux99/Admin-3/assets/92318644/2f187d71-f501-467b-a22f-5f681bd7baba)
</details>

<details>
<summary>2. Sélectionner <em>Créer une machine virtuelle</em></summary>
 
![image](https://github.com/mux99/Admin-3/assets/92318644/bd4839dc-99e4-48e8-9134-d8552f523cea)
</details>

<details>
<summary>3. Garder les options par défaut et paramétrer le reste en fonction de votre future machine virtuelle</summary>
 
Ici j'installe une machine centos 7 voici ma configuration
![image](https://github.com/mux99/Admin-3/assets/92318644/45adc8ba-cf4f-46a2-ba60-c98654ef77b4)
</details>

<details>
<summary>4. Sélectionner le stockage créer dans l'étape précédente</summary>
 
![image](https://github.com/mux99/Admin-3/assets/92318644/52d02c70-e9a7-4903-9b8f-510f603363b1)
</details>

<details>
<summary>5. Personnaliser les paramètres selon votre os et ensuite définir l'<em>Emplacement</em> en sélectionnant voter fichier iso dans <em>Fichier ISO banque de donnés</em> à la place de <em>Périphérique hôte</em> dans le champ <em>Lecteur cd/dvd</em>
</summary>

Les fichiers ISO stockés dans la banque de données de votre environnement de virtualisation sont facilement accessibles et gérables. Vous pouvez stocker toutes vos images ISO au même endroit, ce qui simplifie la gestion et la distribution.

Les fichiers ISO stockés dans la banque de données peuvent être partagés entre plusieurs VM, ce qui peut être utile si vous avez plusieurs machines virtuelles qui nécessitent la même image ISO.

![image](https://github.com/mux99/Admin-3/assets/92318644/8ebcf2c0-da4f-476c-93e4-db34d35952bb)

Sélectionner fichier iso banque de donnés

![image](https://github.com/mux99/Admin-3/assets/92318644/3f4bf114-d8be-4eb1-8361-9b5f05595716)

Sélectionner l'iso correspondant

![image](https://github.com/mux99/Admin-3/assets/92318644/46189baf-1b61-459b-919d-07b779127f31)


</details>

<summary>6. Cliquer sur Terminer
</summary>
</details>


### Cloner une machine virtuelle
Afin d'avoir une deuxième machine virtuelle identique il est préférable et plus rapide/simple de cloner la machine que l'on vient de créer.

Lorsque vous clonez une machine virtuelle, la VM clonée est généralement une copie indépendante de la VM source, ce qui signifie qu'elle a son propre espace mémoire et ses propres données. Cela garantit l'isolation entre les deux VM et permet à chaque VM de fonctionner de manière autonome.
<details>
<summary>1. Naviguer dans la banque de donnée <em>Stockage</em> -> <em>Explorateur de banque de données</em> et copier le fichier vmx de la vm à cloner</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/369d660a-869b-4382-8b4f-5fcfcd633865)
</details>

<details>
<summary>2. Coller le fichier <em>vmx</em> (et les autres si besoin) de la VM dans un second dossier</summary>

</details>

<details>
<summary>3. Créer une nouvelle machine virtuelle en sélectionnant cette fois <em>Enregistrer une machine virtuelle existante</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/bbdd54b4-5d4d-4f65-8a10-356607444fb0)
</details>

<details>
<summary>4. Sélectionner le fichier <em>vmw</em> de la machine copiée et <em>Terminer</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/bbdd54b4-5d4d-4f65-8a10-356607444fb0)
</details>

<details>
<summary>5. Renommer la VM</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/9cb49be3-76a0-4fb6-a23c-4c4850800ccb)
</details>

### Lancer la machine virtuelle
<details>
<summary>1. Sur l'interface web dans Machines virtuelles cliquer sur <em>Mettre sous tension</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/25b52797-bd3a-4ae6-800d-59c09425d71b)
</details>
