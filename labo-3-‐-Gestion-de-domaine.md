# Acces aux gpo
Dans cette étape, on va accéder et modifier les paramètres du (GPO) pour configurer le service de temps Windows.

<details>
<summary>1. Dans la barre de recherche, tapez GPO et sélectionner l'option "Edit group policy"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/d509d7b9-b88d-4281-b4e0-30ce4aa2b669)

</details>

<details>
<summary>2. Entrez dans les "Computer configuration" et sélectionner "Administratives templates"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/365afc00-943f-4811-8c72-0199ec9ce732)


</details>

<details>
<summary>3. Une fois fait, sélectionner "System"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/6ae35911-7ba7-4f0f-a319-681ba5eae3ce)


</details>

<details>
<summary>4. Sélectionner "Windows Time Service"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/c76e7abb-6d5a-4896-a44c-7a742707af02)


</details>

<details>
<summary>5. Une fois dedans, choisissez "Global Configuration Settings"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/d936ce04-e786-48be-8ba0-643ad95db129)


</details>

<details>
<summary>6. Vous tomberez sur ce panneau, soyez sur de cocher "Enabled" pour activer vos règles </summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/e945d587-c525-4dd2-827b-a968b39b793a)

Voici des paramètres généraux à respecter
```
FrequencyCorrectRate : 4

HoldPeriod : 5

LargePhaseOffset : 50000000

MaxAllowedPhaseOffset : 300

MaxNegPhaseCorrection : 300

MaxPosPhaseCorrection : 300

PhaseCorrectRate : 1

PollAdjustFactor : 5

SpikeWatchPeriod : 900

UpdateInterval : 30000

AnnounceFlags : 5

EventLogFlags : 2

LocalClockDispersion : 10

MaxPollInterval : 10

MinPollInterval : 6

CrossSiteSyncFlags : 2

ResolvePeerBackoffMinutes : 15

ResolvePeerBackoffMaxTimes : 7

SpecialPollInterval : 3600

EventLogFlags : 1
```
</details>

# Stratégie de mot de passe
Cette section concerne la configuration des stratégies de mot de passe à l'aide de GPO. Ca nous permet d'ajuster les paramètres de mot de passe selon nos besoins.

<details>
<summary>1. retourner dans les configurations GPO et cette fois-ci, choisissez "Windows Settings" dans "Computer Configuration</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/99e78702-d4b5-4f11-aa31-1019e9c28256)

</details>

<details>
<summary>2. Sélectionner par la suite "Security Settings"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/18c14c51-2f80-46e0-858f-0c3b190d2d65)


</details>

<details>
<summary>3. Ensuite "Account Policies"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/3c95e365-96fc-4ff6-b7fe-59a6f8a07473)


</details>

<details>
<summary>4. Pour finir, sélectionnez "password Policy"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/3ce10eb7-7159-494f-aa32-a30eeab579d9)


</details>

<details>
<summary>5. Vous tomberez sur ce panneau de configuration vous permettant de modifier les valeurs souhaitées pour vos mots de passes</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/d8d9388f-d1f4-4eaf-9675-bedcc3eab3d3)

Beaucoup de champs sont bloquées mais vous pouvez cependant tout de même modifier certaines valeurs comme la longueur maximal du mot de passe

</details>

# Configuration joignabilité RDP
L'objectif de cette étape est de configurer la possibilité de se connecter à distance à un ordinateur graçe au Bureau à distance (RDP). D'abord on va autoriser les utilisateurs qui peuvent se connecter à distance et configurer les paramètre du protocole sur le serveur. On va après effectuer une connexion à distance via l'adresse IP de la machine Windows Server.


<details>
<summary>1. Taper "remote" dans la barre de recherche des configurations et sélectionnez "Allow remote connections to this computer"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/7e287c92-fc72-4e50-a02b-0e826e1a4273)



</details>

<details>
<summary>2. Cochez la case "change settings to allow remote connections to this computer" puis sélectionner "Show settings"</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/5173a466-452b-49d3-be49-477893818cba)



</details>

<details>
<summary>3. Cela ouvrira une fenêtre "System Properties", dedans cocher "Allow remote connections to this computer" puis sur "Apply"
 Ensuite sélectionner "Select Users" pour gérer les utilisateurs capable de se connecter</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/d2121e33-5854-40af-a30c-7d2dd872029f)

</details>

<details>
<summary>4. Ici vous pourrez ajouter ou retirer des utilisateurs capables de se connecter sur votre ordinateur. Cliquez sur "Add" pour passer à l'étape suivante</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/1de7a3c2-5624-481e-a94a-8af018cc34f4)


</details>

<details>
<summary>5. Entrez le nom de l'utilisateur qui doit pouvoir se connecter à distance</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/4b164cbc-f829-4261-9632-18ab6d837e6c)

Pour trouver votre nom d'utilisateur, utilisez la commande "whoami" dans votre invite de commande

![image](https://github.com/mux99/Admin-3/assets/71373002/ca6b759c-be4d-4723-8aac-753015c5dcd3)



</details>

<details>
<summary>7. Se connecter avec l'ip du serveur via remote desktop depuis windows</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/68e7db19-8122-47da-a4a2-228aa2938fbe)

</details>

<details>
<summary>8. Ensuite se connecter à son hyperviseur (hyp02) et lancer l'application remote desktop sur son windows. Taper l'ip de la machine windows server et le mot de passe du compte sur lequel se connecter </summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/d2dd2970-4be9-417c-bc6f-1d9c60e7da3c)

</details>



<details>
<summary>9. Si tout s'est bien passé, vous pourrez vous connecter à distance</summary>

![image](https://github.com/mux99/Admin-3/assets/71373002/f37b5aa0-8952-4f9d-9c80-b7aa8695a137)

</details>

## Auteurs
Auteurs : Julien Meire, Simon Moers