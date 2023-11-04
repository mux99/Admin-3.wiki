Le but est que les machines aient les bons vlan IDs. Dans ces etapes on va donc configurer le port groupe correspondant
## Introduction
Ce document vous guide à travers la configuration de l'infrastructure pour le TP Admin-3. Assurez-vous de suivre ces étapes pour obtenir une configuration fonctionnelle.

## Ports group
Nous allons maintenant configurer les Ports group pour garantir que nos machines virtuelles aient les bons VLAN IDs. Les VLAN IDs sont utilisés pour segmenter le trafic réseau et garantir une communication sécurisée et efficace entre nos machines virtuelles.
<details>
<summary>1. Se déplacer dans la configuration réseau de l’ESXi et chercher le Port Group VMs.</summary>

</details>

<details>
<summary>2. L'ID est 250 on va donc le Remplacer par l’ID de VLAN attribué.</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/36c768b5-4528-4967-9a4b-5a86df8dfd25)

</details>

## Interface réseaux VMKernel
L'interface réseau VMKernel est essentielle pour gérer le trafic réseau lié au stockage réseau (SAN) de nos machines virtuelles.

Elle isole le trafic de données basiques du trafic de données de stockage, garantissant qu'elles n'entrent pas en conflit.
Elle permet d'apporter des règles de sécurité comme de l'authentification et du chiffrement.
Permet de gérer le trafic de cluster permettant de garantir une disponibilité pour les données stockées. 

Configurez le VMKernel attaché au PortGroupe
SAN avec l’adresse IP de la colonne “ESX1 SAN IP”. Dans notre cas l'ip est ```10.0.2.22```


<details>
<summary>1. Aller dans l’onglet <em>“VMkernel NICs”</em>.</summary>

Ça correspond globalement aux interfaces réseaux de ESXi.

</details>

<details>
<summary>2. Configurer le VMKernel du PortGroupe SAN avec l’IP attribuée<em>. La logique dans mon cas serait l'ip 10.0.2.1 qui est l'ip .1 de mon ESXI SAN IP</summary>

Il faut passer la configuration IPV4 en statique et attribué l'adresse correspondante. 
![image](https://github.com/mux99/Admin-3/assets/92318644/0ebd87db-5a9f-46b1-a66a-bb524e169692)

</details>

## Auteur
Auteur : Simon Moers, Julien Meire