## Introduction
Pour créer des machines virtuelles, on abesoin d'un datastore, pour stocker les fichiers de configuration et les fichiers de disques des VMs. 
Dans ce cas, on un SAN distant géré par un système d'exploitation TrueNAS. ESXi accédera à ce stockage distant via le protocole iSCSI. 
Ca permettra de centraliser et d'accéder aux ressources de stockage nécessaires pour les différentes machines virtuelles.

## Adaptateur ISCI
<details>
<summary>1. Aller dans <em>Stockage</em> et ensuite sélectionner l'onglet <em>adaptateurs</em></summary>

</details>

<details>
<summary>2. <em>Configurer ISCI</em> une fois l'adaptateur ISCI sélectionné. Ensuite modifier le champ <em>Authentification CHAP</em> en utiliser CHAP</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/b53a2eb1-95b4-49b9-a0a3-0d8ee5cc37b1)
</details>

<details>
<summary>3. Modifier le Nom et Secret (ID du groupe et Secret donné) </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/b0700c90-d449-426b-bc55-4265c41e03f5)
</details>


<details>
<summary>4. Changer le “dynamic discovery” de l’adaptateur pour qu’il pointe sur l’adresse IP
correspondant au TrueNAS. Il s’agit de l’IP .1 du subnet de votre ESXi SAN IP </summary>

</details>

## Créer un datastore
<details>
<summary>1. Dans la section Stockage, <em>Nouvelle banque de donnée</em> </summary>
</details>
<details>
<summary>2. Sélectionner <em>Créer une banque de donnée VMFS</em> et sélectionner le disque correspondant</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/aaf28050-8447-4bff-af78-66316f154cd2)


- Créer une banque de donnée VMFS
- Sélectionner le disque NAS - ISCI
- Terminer par défaut et sélectionner oui
</details>