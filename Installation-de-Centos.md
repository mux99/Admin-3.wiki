### Créer un stockage
<details>
<summary>1. Depuis l'interface aller dans <em>Stockage</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/51c02a48-13ff-4622-b4e0-95dd4fec1f20)
</details>
<details>
<summary>2. <em>Nouvelle banque de données</em> et selectionner <em>Créer une banque de donénes VMFS</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/d8f6aa6c-1ca0-4826-87a4-838a5b811549)
</details>
<details>
<summary>3. Entrer le nom et sélectionner le disque créer auparavant ensuite <em>suivant</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/6c3f0479-f597-4dbf-a3d3-057700d5aeeb)
</details>

<details>
<summary>4. Sélectionner les options de partitionnement par défaut ensuite <em>suivant</em> et <em>Terminer</em></summary>
 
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
<summary>4. Sélectionner le stockage créer dans l'étape antécédante</summary>
 
![image](https://github.com/mux99/Admin-3/assets/92318644/52d02c70-e9a7-4903-9b8f-510f603363b1)
</details>

<details>
<summary>5. Personnaliser les paramètres selon votre os et ensuite définir l'<em>Emplacement</em> en sélectionnant voter fichier iso dans <em>Fichier ISO banque de donnés</em> à la place de <em>Périphérique hôte</em> dans le champ <em>Lecteur cd/dvd</em>
</summary>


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
Afin d'avoir une deuxième machine virtuelle identique il est préférable et plus rapide/simple de clôner la machine que l'on vient de créer

<summary>5. </summary>
 
![image](https://github.com/mux99/Admin-3/assets/92318644/8ebcf2c0-da4f-476c-93e4-db34d35952bb)
</details>

### Lancer la machine virtuelle