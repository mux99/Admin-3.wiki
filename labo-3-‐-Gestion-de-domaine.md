# Acces aux gpo
Dans cette étape, on va accéder et modifier les paramètres du (GPO) pour configurer le service de temps Windows.

Les stratégies de groupe (GPO) sont des fonctions de gestion permettant la gestion des ordinateurs et des utilisateurs dans un environnement Active Directory.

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

Ces paramètres vous permettent de modifier l'écart entre l'heure de votre machine et l'heure actuelle. 

Pour réinitialiser l'horloge d'un ordinateur, il faut d'abord vérifier le décalage CurrentTimeOffset, entre l'heure actuelle et l'heure de l'horloge de l'ordinateur pour déterminer si le décalage est inférieur à la valeur MaxAllowedPhaseOffset.

CurrentTimeOffset ≤ MaxAllowedPhaseOffset : ajustez progressivement l'horloge de l'ordinateur en utilisant la fréquence d'horloge.
CurrentTimeOffset > MaxAllowedPhaseOffset : réglez immédiatement l’horloge de l’ordinateur.
Ensuite, pour ajuster l'horloge de l'ordinateur en utilisant la fréquence d'horloge, on calcule une valeur PhaseCorrection. Cet algorithme varie selon la version de Windows :

Windows Server 2016 et versions ultérieures :

PhaseCorrection_raw = (CurrentTimeOffset) ÷ (16 × PhaseCorrectRate × pollIntervalInSeconds)

MaximumCorrection = (CurrentTimeOffset) ÷ (UpdateInterval ÷ 100)

PhaseCorrection = min (PhaseCorrection_raw, MaximumCorrection)

Windows Server 2012 R2 et versions antérieures :

Pour obtenir la valeur SystemClockRate, vous pouvez utiliser la commande suivante et la convertir de secondes en ticks d'horloge en utilisant la formule de (secondes × 1 000 × 10 000) :

PhaseCorrection = (CurrentTimeOffset) ÷ (PhaseCorrectRate × UpdateInterval)

Toutes les versions de Windows utilisent la même équation finale pour vérifier PhaseCorrection :

PhaseCorrection ≤ SystemClockRate ÷ 2

Pour voir les valeurs SystemClockRate et pollIntervalInSeconds (mesurées en secondes), ouvrez une fenêtre d'invite de commande, puis exécutez w32tm /query /status /verbose

Vous devriez obtenir quelque chose comme cela : 
```
Leap Indicator: 0(no warning)
Stratum: 1 (primary reference - syncd by radio clock)
Precision: -23 (119.209ns per tick)
Root Delay: 0.0003538s
Root Dispersion: 0.0100002s
ReferenceId: 0x00000000 (unspecified)
Last Successful Sync Time: 5/23/2023 7:51:39 PM
Source: VM IC Time Synchronization Provider
Poll Interval: 6 (64s)
 
Phase Offset: -0.0000013s
ClockRate: 0.0156250s
State Machine: 2 (Sync)
Time Source Flags: 3 (Authenticated Hardware )
Server Role: 0 (None)
Last Sync Error: 0 (The command completed successfully.)
Time since Last Good Sync Time: 15.7344985s
```

Le résultat de la commande présente l’intervalle d’interrogation en tics d’horloge et en secondes. Les équations utilisent la valeur mesurée en secondes. La sortie présente la fréquence d'horloge en secondes. Pour voir la valeur SystemClockRate en tics d'horloge, utilisez la formule suivante :

(valeur en secondes) × 1 000 × 10 000

Remplissez les paramètres du panneau de configuration avec les votre et laissez les autres paramètres à leur valeur par défaut.

Voici deux exemples de ce qu'il se passe en fonction de retards différents.

Prenons l'exemple d'un retard de 3 minutes , l’horloge de votre ordinateur est 11h05 et l’heure actuelle est 11h08 :

PhaseCorrectRate = 1

UpdateInterval = 30 000 ticks d'horloge

SystemClockRate = 156 000 ticks d'horloge

MaxAllowedPhaseOffset = 10 min = 600 secondes = 600 × 1 000 × 10 000 = 6 000 000 000 ticks d'horloge

CurrentTimeOffset = 3 minutes = 3 × 60 × 1 000 × 10 000 = 1 800 000 000 ticks d'horloge

CurrentTimeOffset est-il ≤ MaxAllowedPhaseOffset ?

1 800 000 000 ≤ 6 000 000 000 = Vrai

Cela correspond t-il à l'équation vu précédemment ?

```
(CurrentTimeOffset) ÷ (PhaseCorrectRate × UpdateInterval) ≤ SystemClockRate ÷ 2

(1,800,000,000) ÷ (1 × 30,000) ≤ 156,000 ÷ 2

60,000 ≤ 78,000 = True
```
Dans ce cas, l'horloge est lentement mis à jour.

Mais dans un cas où le retard est supérieur, l’horloge de votre ordinateur est 11h05 et l’heure actuelle est 11h09 :

PhaseCorrectRate = 1

UpdateInterval = 30 000 ticks d'horloge

SystemClockRate = 156 000 ticks d'horloge

MaxAllowedPhaseOffset = 10 min = 600 secondes = 600 × 1 000 × 10 000 = 6 000 000 000 de ticks d'horloge

CurrentTimeOffset = 4 min = 4 × 60 × 1 000 × 10 000 = 2 400 000 000 ticks d'horloge

CurrentTimeOffset est-il ≤ MaxAllowedPhaseOffset ?

2 400 000 000 ≤ 6 000 000 000 = Vrai

```
(CurrentTimeOffset) ÷ (PhaseCorrectRate × UpdateInterval) ≤ SystemClockRate ÷ 2

2,400,000,000 ÷ (30,000 × 1) ≤ 156,000 ÷ 2

80,000 ≤ 78,000 = False
```

Cette fois ci, l'équation n'est pas vérifié et l'heure est mise à jour automatiquement.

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