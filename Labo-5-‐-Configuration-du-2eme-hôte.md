Durant cet étape du labo, les étapes ne sont pas autant détaillé qu'avant car nous répetons simplement des étapes déja éffectués et comprises si vous êtes arrivé au labo 5 en passant par la mise en place des autres labos. Dans le cas contraire ou si vous avez oubliez des manipulation: [Référence au labo 2](https://github.com/mux99/Admin-3/wiki/labo-2-%E2%80%90-acc%C3%A8s-%C3%A0-ESXI)

## Configuration de l'IP
Depuis la consolke Proxmox notre deuxième hôte esx est disponible

<details>
<summary>1.Changez l’adresse IP de management. Le but est d'attribuer une adresse différente au premier host. Nous avions quant à nous <em>172.31.202.23</em> sur le premier host, nous attribuerons donc <em>172.31.202.123</em> sur le deuxième</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/bfe277b4-eabf-46cf-99bb-45a7ddbd0c49)

</details>

<details>
<summary>2. Par sécurité, changez le mot de passe et l'utilisateur</summary>

</details>

## Configuration ESX
Dans la section *mise en réseau*
<details>
<summary>1. Comme pour le premier host, nous allons créer 3 vSwitch. VMs ayant comme uplink vmnic3 / SAN ayant comme uplink vmnic2 /  vMotion ayant comme uplink vmnic1</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/17f24787-b2fe-4581-afaa-87809ccb0fdf)

![image](https://github.com/mux99/Admin-3/assets/92318644/43751352-f514-44b7-aa58-2734d017ad3c)

Effectuez la même opération pour le vSwitch vMotion

Vérification: l'onglet *Commutateurs virtuels* devrait comporter les 3 vSwitch


</details>

<details>
<summary>2. Nous allons maintenant supprimer le Port Group VM Network</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/df7e1f0b-9d12-4a8d-b81b-11869193c630)

</details>

<details>
<summary>3. Il faut ensuite créer un port group VMs sur le vSwitch VMs en lui attribuant le VLAN que vous avez attribué a votre premier host. Pour ma part c'est le vlan d'id 223</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/542472aa-dd73-441d-b315-eb3a4a0900eb)

</details>

<details>
<summary>4. Après ca on va créer un port group SAN sur le vSwitch SAN et un port group vMotion sur le vSwitch vMotion</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/c44c451c-74a1-4a15-a40d-0ae684379528)

</details>

<details>
<summary>5. Dans l'onglet <em>NIC VMkernel</em>, on ajoute un NIC VMlkernel avec pour groupe de port **SAN**. L'ip est définie en statique et l'adresse est pour nous <em>10.0.2.123</em> étant donné que le host 1 avec pour adresse NIC VMkernel <em>10.0.2.23</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/cd762b6b-c4f6-47b2-8fae-2263fac754d6)

</details>

<details>
<summary>6. Il faut créer un adaptateur de stockage ISCI. Sélectionnez <em>Utiliser CHAP</em> en indiquant votre nom et secret (les mêmes que pour le host 1). Le but est de lier ensuite le VMkernel du groupe SAN soit vmk1 dans notre cas. Pour les cibles dynamiques, on renseigne l'ip <em>10.0.2.1</em>. Je vous rapelle que il s’agit de l’IP .1 du subnet de votre ESXi SAN IP </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/4713dc16-a5b4-4c44-9cc8-3c55f944b0f4)


![image](https://github.com/mux99/Admin-3/assets/92318644/a0e94c61-542e-48bc-b1e7-58359c55da53)


![image](https://github.com/mux99/Admin-3/assets/92318644/d5d4f19c-4c28-463a-9c9f-f152d12c8969)


</details>

Nous en avons terminé la configuration de ce deuxième host qui permettra une migration de nos VM. Pour la configuration vCenter: [Configuration vCenter](https://github.com/mux99/Admin-3/wiki/Labo-5-%E2%80%90-Vcenter)
