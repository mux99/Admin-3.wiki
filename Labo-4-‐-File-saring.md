L'objectif ici est de permettre à un utilisateur qui n'a pas accès à l'active directory de transmettres des fichiers ou dossier vers celui-ci.

# Création d'un groupe de sécurité nommé 'HR' et ajouter un utilisateur à ce groupe
Le but est de créer un groupe de sécurité afin qui'il ait accès ensuite au network drive que l'on va créer par la suite.

<details>
<summary>1. Premièrement nous allons créer un groupe nommé "HR". Assuez-vous de sélectionner <em>Security</em> dans l'option <em>Group type</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/59c7718d-4782-4230-9b4a-da10c79bcf30)

</details>

<details>
<summary>2. Ajouter un utilisateur au groupe HR en cliquant sur <em>add to a group</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/d23ff163-b821-45ef-bdee-9e07cc117349)

</details>

<details>
<summary>3. Entrer le groupe HR et <em>check names</em> pour s'assurer que le groupe est bien existant</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/05ee7705-a054-4144-81d4-3235e29ab82b)

</details>

## Vérification

<details>
<summary>1. S'assurer que l'utilisateur à bien été ajouté au groupe HR dans la section <em>member of</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/57c41599-5d51-48b8-8b4f-8783cba4db02)

</details>

# Configurez votre Active Directory pour avoir un dossier partagé dont tout utilisateur  
du groupe HR peut modifier le contenu.  

<details>
<summary>1. Créer un dossier share dans le disque <em>(C:)</em> du pc</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/f765f402-fd3f-4ef6-9178-3c264cb38b2c)

</details>

<details>
<summary>2. cliquer sur <em>Advanced settings</em> dans la section <em>sharing</em> des propriétés de ce dossier</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/1c93e638-f116-49ab-bbba-be3ab436a6e1)

</details>

<details>
<summary>3. Créer un groupe nommé <em>HR</em> pour le groupe correspondant et les utilisateurs de ce groupe</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/cc46fa9c-c843-45f3-923f-669c563f393f)

</details>

<details>
<summary>4. Dans les paramètres avancés, sélectionner l'option <em>share this folder</em> avec pour nom <em>HR</em> et cliquer sur <em>permission</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/aa8e40c2-df1c-4800-94aa-57226d300354)

</details>

<details>

<summary>5. Ajouter le groupe <em>HR</em> aux permissions</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/0a1f2869-606e-4c6f-9ddc-d909bb8b600e)

</details>

<details>

<summary>6. Donner les permissions en sélectionnant <em>Full controll</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/34deb37a-e274-4fef-861c-a2e954146a53)

</details>


# Placez deux fichiers dans ce dossier : creation.csv et suppression.csv 

<details>
<summary>1. créer deux fichiers <em>creation.csv</em> et <em>suppression.csv</em> dans le dossier <em>share/HR</em> en se rendant sur \\le-serveur\share. Dans notre cas <em>\\Net01-server\hr</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/fdee6f52-1fda-4579-b941-e1e6d37d0ccd)

</details>

# Créez une GPO qui crée automatiquement un disque réseau U: associé à ce dossier  
partagé, pour tout les utilisateurs du domaine étant membre du groupe ‘HR’.

<details>
<summary>1. Ouvrir le group policy management depuis les outils du serveur. <em>Tools -> Group Policy Management</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/6924dc6c-8a03-4340-94bf-7a7dadbffea2)

</details>

<details>
<summary>2. clic droit sur le dossier contenant vos utilisateurs, dans notre cas <em>utilisateurs</em> et cliquer ensuite sur <em>Create a GPO in this domain</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/faf37825-8438-4af6-b681-d999b24cfdab)

</details>

<details>
<summary>3. clic droit sur le dossier contenant vos utilisateurs, dans notre cas <em>utilisateurs</em> et cliquer ensuite sur <em>Create a GPO in this domain</em> et le nommer <em>Map U Drive HR</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/faf37825-8438-4af6-b681-d999b24cfdab)

</details>

<details>
<summary>4. Cliquer sur <em>edit</em>. Une page Drive Map va s'ouvrir</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/a14cd454-e35f-4716-ac68-f6dba8e405fe)

</details>

<details>
<summary>5. Faire un clic droit <em>New</em> -> <em>Mapped Drive</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/c692ca9e-3c70-4416-99d9-46f61c759ebf)

</details>

<details>
<summary>6. Sélectionner l'action <em>update</em> et déterminer la location du serveur, dans notre cas <em>\\Net01-server\hr</em>. Choisir comme lettre <em>U</em> et ne pas faire d'autre changement</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/2a520be7-b809-4edb-a62f-88e96fd5f7a7)

</details>

<details>
<summary>7. Dans l'onglet <em>Common</em>, sélectionner les checkbox <em>Run in logged</em> et <em>Item-level...</em>. ensuite Target editor</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/046764b4-d955-43b0-a26b-9d9e54ad5ec8)

</details>

<details>
<summary>8. Cliquer sur <em>New</em> et ensuite <em>Organizational Unit</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/e60c16ac-2620-422c-a910-610e6cd7d339)

</details>

<details>
<summary>9. Sélectionner votre dossier utilisateurs. Ensuite <em>Apply</em> et <em>ok</em>.</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/8f454bce-fc6e-4e57-b647-74b95040c0a1)

</details>

## Vérification
<details>

<summary> 1. S'assurer que le network drive est bien créer et disponnible avec le U: depuis un utilisateur HR seulement. </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/fff7cce9-a934-491c-ad46-db4f6f2b05e3)

</details>

## Auteurs
Auteurs : Simon Moers
