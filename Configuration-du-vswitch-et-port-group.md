L'objectif ici est d'avoir deux ports groupes (VLANs) grâce au vswitch

Un vswitch est un composant de réseau virtuel qui permet aux VMs de communiquer entre elles et avec des réseaux externes.

## Vswitch

### Configuration
un <em>uplink</em> est une connexion réseau montante qui relie un dispositif local (comme un commutateur ou un routeur) à un réseau étendu ou à un réseau de niveau supérieur. Ils sont essentiels pour fournir une connectivité vers d'autres réseaux et permettre aux dispositifs locaux d'accéder au réseau étendu.

Dans notre cas nous n'avons qu'un seul <em>uplink</em> c'est pourquoi on utilise le vswitch de base.

Il faut tout de même vérifier la configuration de ce vswitch:

<details>
<summary>1. Dans Vswitch0, <em>Modifier</em> et s'assurer des paramètres</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/25fa0839-2ba2-4a58-9b7f-359975c35e6b)
</details>

### Ajouter un Vswitch
<details>
<summary>1. Naviguer dans <em>Mise en réseau</em> -> <em>Commutateurs virtuels</em> et cliquer sur <em>créer</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/166aada5-cda4-4a74-86cc-f57f632715ae)
</details>

<details>
<summary>2. Laisser les paramètres par defaut et choisir un uplink si disponible/besoin</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/3e3716be-2f1e-4e11-8749-10f674bdceb8)
</details>



## Port groups
### Ajouter un port group

Un port group est une entité logique qui regroupe plusieurs ports virtuels de VMs au sein d'un vswitch et de leur appliquer des règles de configuration réseau similaires, cela inclut des paramètres tels que la vitesse du réseau et les VLAN.

Chaque port virtuel correspond à une interface réseau virtuelle de la VM.

Un VLAN est une méthode de segmentation logique d'un réseau local (LAN) physique en plusieurs sous-réseaux virtuels indépendants au sein du même LAN.
<details>
<summary>1. Dans <em>Groupes de ports</em> de la section réseau cliquer sur <em>ajouter un groupe de port </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/76bf1e2f-1eec-4ab9-86ee-3317a838304d)
</details>

<details>
<summary>2. Modifier l'<em>id du vlan</em> en fonction de votre réseau actuel et vlan enregistrés, sélectionner ensuite le vswitch correspondant à votre réseau </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/a00becec-4a08-4650-86f3-e4e423975401)
</details>

### Attribuer un port group à une machine

<details>
<summary>Aller dans la modification de votre machine virtuelle et dans sélectionner l'<em>adaptateur réseau</em> souhaité</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/8bc54962-413d-4c65-92fa-a1b3ed10c5ca)
</details>

<details>
<summary>De cette façon vous séparer vos différents ports group</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/44aed14d-ba31-4e82-aa6d-14888e845ef6)
</details>

