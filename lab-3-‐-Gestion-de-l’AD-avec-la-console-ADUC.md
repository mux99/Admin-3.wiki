## Création de OU
Le but ici est de créer des OU et un utilisateur pour pouvoir ensuite gérer l'AD entre les différents devices.

<details>
<summary>1. Dans le server manager du windows server, ouvrir la console <em>Active Directory Users and Computer</em> pour ensuite gérer l'active directory</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/629a1f6a-91b0-4f3f-93ef-b160582ddfce)

</details>

<details>
<summary>2. Faire un clic droit et cliquer sur <em>Organizational Unit</em> et ensuite <em>New</em> pour créer notre première OU. Dans notre cas on créer 3 OU: <em>utilisateurs</em>, <em>groupes</em> et <em>ordinateurs</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/bbcf3e99-8945-46f2-995e-867744c2b751)

</details>

<details>

<summary>3. Leur attribuer un nom (voir étape 2) et sélectionner la checkbox en dessous</summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/496aa959-1be6-4fcf-bdc2-1594b166cafd)

</details>

<details>

<summary>4. On peut voir ci dessous que notre OU <em>utilisateurs</em> à bien été créer</summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/61985b69-886c-4f54-a27a-27d614d44d22)

</details>

## Création d'un utilisateur dans l'OU "utlisateurs"
Nous allons maintenant créer un utlisateur dans l'OU pour pouvoir ensuite l'ajouter dans un groupe d'OU et gérer différents appareils

<details>

<summary>1. Sélectionner l'OU <em>utilisateurs</em>. Clic droit et <em>New</em> ensuite <em>User</em> car on veut créer un nouvel utilisateur pour cette étape</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/e62d5b02-7809-4f85-821d-4e2d7e064f7b)

</details>

<details>

<summary>2. Mettre en place le mot de passe et sélectionner la checkbox <em>Password never expires</em> pour la facilitée </summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/7cf7da21-64df-4703-9fdd-9c9317f1fe65)

</details>

<details>

<summary>3. Mettre en place le mot de passe et sélectionner la checkbox <em>Password never expires</em> pour la facilitée </summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/7cf7da21-64df-4703-9fdd-9c9317f1fe65)

</details>

## Créer un groupe

<details>

<summary>1. Créer un nouveau groupe dans l'OU <em>groupes</em>. Cliquer sur <em>New</em> ensuite <em>Group</em> </summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/22d869fe-4eef-4bba-a7dc-89a9a0154978)

</details>

<details>

<summary>2. on choisit sécurity group car on ne sait pas a quel point on va devoir gerer le groupe que l'on créer et c'est en général le type le plus utilisé.</summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/a8c01e0e-1750-4f25-9677-eece7681a8a0)

</details>

## Ajouter un utilisateur à un groupe
<details>

<summary>1. Sélectionner l'utilisateur à ajouté dans un groupe et cliquer sur <em>Add to a group</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/4a0644b3-bbf5-4ad3-8b4f-0afeed13a936)

</details>

<details>

<summary>2. Sélectionner le type d'objet.</summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/505ff215-7147-4561-bcfc-ce2e00a4493b)


</details>

<details>

<summary>3. Sélectionner le groupe correspondant en entrant le nom du groupe et <em>Check Names</em> pour s'assurer que le groupe existe .</summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/eb1def92-0918-4024-a453-aec0b23ca571)


</details>

<details>
<summary>3. Sélectionner le groupe correspondant en entrant le nom du groupe et <em>Check Names</em> pour s'assurer que le groupe existe .</summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/eb1def92-0918-4024-a453-aec0b23ca571)


![image](https://github.com/mux99/Admin-3/assets/92318644/aec57b26-77fa-4960-acb3-bcda0528fabc)



</details>

## Configuration AD et vérification
<details>
<summary>1. Revenir sur le poste windows client.</summary>


</details>

<details>
<summary>2. Configurer le serveur AD comme serveur DNS. On change le groupe domain par dans notre cas <em>mycompany.local</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/12407ac3-7db8-4e73-89d4-6ff720244f67)


</details>

## Vérification et changement d'OU
<details>
<summary>1. Après redémarrage de l'appareil windows-client, s'assurer que le windows-client se trouve dans le OU Computer.local</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/64974fa6-5ae9-48b8-88d6-d0c4adea4995)


</details>

<details>
<summary>2. Clic droit sur le computer windows-client et ensuite cliquer sur <em>Move</em> </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/707a35e3-da35-4186-bffa-2495c590996f)


</details>

<details>
<summary>3. Sélectinoner le OU ou déplacé le windows-server, dans notre cas nous le voulons dans <em>ordinateurs</em> </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/2a0955ed-d210-4d41-90c1-eed5d8322da4)


</details>

Il faut maintenant s'assurer que notre Windows Client se trouve bien dans son nouvel OU
<details>
<summary>4. Sélectinoner le OU <em>ordinateurs</em> et remarquer la présence du client windows </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/594667b6-140f-432d-bfc7-6d3f949aa135)


</details>

## Connexion sur le poste client avec le compte admin du domaine. (+ vérification)

ps: pour connaitre le compte de connexion, il suffit depuis la console aduc dans les utilisateurs -> clic droit sur le user <em>propriété</em> et se déplacer dans l'onglet <em>Account</em>.
<details>
<summary>1. Se connecter au compte clien créer auparavant. Dans notre cas c'est le compte <em>smoers</em> </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/9c1c2e21-9061-425b-a546-4886d6891abd)


</details>

<details>
<summary>2. taper dans le powershell la commande <em>whoami</em> pour s'assurer que vous êtes conencté avec le compte en question </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/da95a1fb-711f-429a-a15c-64e6ca9e61f4)


</details>


## Auteur
Auteurs : Simon Moers, Meire Julien