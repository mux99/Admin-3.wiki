**NOTE**: Le vpn n'ayant pas de résolution DNS, d'abord accéder au site proxmox et lancer sa machine. Retenir l'ip correspondante (défini en statique) et ensuite activer le VPN et y accéder.

## Introduction
Ce document permet la gestion de la configuration de l'infrastructure afin d'accéder premièrement à ESXI.

VMware ESXi est un système d'exploitation de type bare-metal conçu pour la virtualisation de serveurs. Il permet de créer et de gérer des machines virtuelles sur un serveur physique sans devoir posséder de système d'exploitation hôte complet. Cette pratique permet d'améliorer l'efficacité et la flexibilité de l'infrastructure informatique.

## Connexion Proxmox
Proxmox permet de gérer des machines virtuelles. Nous allons donc nous connecter à Proxmox afin de configurer notre machine ESXI.
Le but ici est de simplement se connecter à l'interface de Proxmox.

1. Se connecter à https://hyp-01.lssystem.be

<details>
<summary>2. Connexion avec son username/mot de passe attribué en sélectionnant labo dans le choix <em>"Realm"</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/a5a82b6b-d8b0-4d7a-9fc3-25850f7cda53)

</details>

## Lancement VM
<details>
<summary>1. Se connecter à sa machine virtuelle -> clic droit -> <em>start</em></summary>

La machine a été attribuée par rapport à l'identifiant du groupe (4 + id grp + 1), dans mon cas c'est le groupe 22

![image](https://github.com/mux99/Admin-3/assets/92318644/f23a3c07-ae0b-4862-ab97-81a923bb05a4)

</details>

## Changement d'IP / modification mot de passe
Une adresse IP dynamique via dhcp lui est attribuée. C'est pourquoi il lui faut une IP statique fixe.

Le serveur DHCP alloue une adresse IP à la machine pour une durée définie. Une fois le délais expiré, la machine doit renouveler son adresse IP en renvoyant une nouvelle demande au serveur. Il est plus facile de lui attribuer une adresse statique pour toujours s'y connecter avec la même adresse, plutôt que de devoir vérifier sa nouvelle adresse avant de la joindre.

<details>
<summary>1. Ouvrir la console depuis proxmox de nouveau clic droit -> <em>console</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/f51aa00e-930d-41df-99e5-3991c1398e6d)
</details>

<details>
<summary>2. Aller dans la configuration de réseau du ESXI (F2 -> <em>Configure management network</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/2cd24b15-0b92-47f2-990b-b5ac0ab412ae)
</details>

<details>
<summary>3. Sélectionner IPV4 configuration et attribuer l'adresse ip statique correspondante </em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/7ff6f203-2bfd-49f6-bf96-183e4dd25951)
</details>


<details>
<summary>4. Modifier Le mot de passe par défaut </em></summary>

De nouveau dans la configuration (F2) mais cette fois <em> configure password</em>
</details>

## Connexion VPN

L'utilisation d'un VPN va créer un tunnel chiffré par lequel transiteront les données, permettant de les protégées contre les interceptions.
Le VPN permet également d'authentifier ses utilisateurs pour que seul ceux ayant la légitimité de l'utiliser, puissent le faire.
De plus, grâce à lui, nous pouvons nous connecter à notre serveur ESXi depuis n'importe où tant que nous disposons d'une connexion internet.

Le VPN utilisé n'a pas toujours de résolution DNS. Par conséquent, il est essentiel de suivre une séquence précise pour accéder à Proxmox et configurer l'adresse IP statique. Ensuite, vous pourrez activer le VPN pour accéder aux ressources nécessaires.

<details>
<summary>1.Installer <em>OpenVPN</em> via le site web</summary>

Sélectionner la version en fonction du PC
![image](https://github.com/mux99/Admin-3/assets/92318644/4ed14ca0-e56d-4c78-af14-4a10094cd7d6)
</details>

<details>
<summary>2.Télécharger le fichier de connexion VPN pour accéder au Proxmox en cliquant sur <em>importer</em> -> <em>Importer fichier...</em></summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/f9474b99-0841-4797-a277-825b0e5abaaf)
</details>

<details>
<summary>3.Se connecter avec Username + mot de passe</summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/81a13af4-a321-43ce-9918-c0ebe1ad41c8)
</details>

<details>
<summary>4.Accéder au ESXI démarré auparavant depuis Proxmox</summary>

Se connecter via naviguateur avec l'ip statique configurer ci-dessus
![image](https://github.com/mux99/Admin-3/assets/92318644/11d4719e-11d9-4bcc-ac00-83e9573d0148)
</details>

## Auteurs
Auteurs : Simon Moers, Meire Julien
