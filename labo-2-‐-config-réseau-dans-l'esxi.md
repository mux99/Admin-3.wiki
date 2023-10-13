Le but est que les machines aient les bons vlan IDs. Dans ces etapes on va donc configurer le port groupe correspondant
## Ports group

<details>
<summary>1. Se déplacer dans la configuration réseau de l’ESXi et chercher le Port Group VMs.</summary>

</details>

<details>
<summary>2. L'ID est 250 on va donc le Remplacer par l’ID de VLAN attribué.</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/36c768b5-4528-4967-9a4b-5a86df8dfd25)

</details>

## Interface réseaux VMKernel
 Configurez le VMKernel attaché au PortGroupe
SAN avec l’adresse IP de la colonne “ESX1 SAN IP”.


<details>
<summary>1. Aller dans l’onglet <em>“VMkernel NICs”</em>.</summary>

Ça correspond globalement aux interfaces réseaux de ESXi.

</details>

<details>
<summary>2. Configurer le VMKernel du PortGroupe SAN avec l’IP attribuée<em>.</summary>

Il faut passer la configuration IPV4 en statique et attribué l'adresse correspondante 
![image](https://github.com/mux99/Admin-3/assets/92318644/0ebd87db-5a9f-46b1-a66a-bb524e169692)

</details>