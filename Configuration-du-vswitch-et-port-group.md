L'objectif ici est d'avoir deux ports groupes (VLANs) grace au vswitch

## Vswitch

### Configuration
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
### 