# Exécution automatique du script  

## Mise en place des scripts pour la création/suppression des utilisateurs depuis le disque réseau
Le premier script *create-HR.ps1* reste le même que l'on avait créer auparavant, il suffit simplement de changer la première ligne qui est l'emplacement du fichier de creation csv par *$CSVFile = "\\Net01-server\hr\creation.csv"*. Assurez-vous aussi d'avoir bien créer les deux fichiers csv *creation.csv* et <em>suppression.csv</em>.

- *creation.csv* contient les users à créer au prochain lancement:
exemple; 

```
"Prenom";"Nom";"Fonction";"MotDePasse"
"Fabrice";"Duchene";"Directeur";
```
Le mot de passe sera généré automatiquement et a changer au prochain login (comme le script précédent).

- *create-HR.ps1*:
```
$CSVFile = "\\Net01-server\hr\creation.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

# Fonction pour générer un mot de passe excluant certains caractères spéciaux
function Generate-RandomPassword {
    param (
        [int]$length
    )

    $upperCaseChars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
    $lowerCaseChars = 'abcdefghijklmnopqrstuvwxyz'
    $numericChars = '0123456789'
    $specialChars = '!,:§&-*=+<>'

    $password = ''

    # Ajouter au moins une majuscule, une minuscule, un chiffre et un caractère spécial
    $password += $upperCaseChars | Get-Random -Count 1
    $password += $lowerCaseChars | Get-Random -Count 1
    $password += $numericChars | Get-Random -Count 1
    $password += $specialChars | Get-Random -Count 1

    # Générer le reste du mot de passe
    $remainingLength = $length - 4
    $validChars = $upperCaseChars + $lowerCaseChars + $numericChars + $specialChars
    $random = 1..$remainingLength | ForEach-Object { Get-Random -Maximum $validChars.Length }
    $password += -join ($random | ForEach-Object { $validChars[$_] })

    # Mélanger le mot de passe pour plus de sécurité
    $password = -join ($password.ToCharArray() | Get-Random -Count $password.Length)

    # Assurer que la longueur est exacte
    $password = $password.Substring(0, $length)

    return $password
}

Foreach($Utilisateur in $CSVData){

    $UtilisateurPrenom = $Utilisateur.Prenom
    $UtilisateurNom = $Utilisateur.Nom
    $UtilisateurLogin = ($UtilisateurPrenom).Substring(0,1) + "." + $UtilisateurNom
    $UtilisateurEmail = "$UtilisateurLogin@mycompany.local"
    $UtilisateurFonction = $Utilisateur.Fonction

    # Vérifier la présence de l'utilisateur dans l'AD
    if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurLogin}) {
        Write-Warning "L'identifiant $UtilisateurLogin existe déjà dans l'AD"
    }
    else {
        $UtilisateurMotDePasse = Generate-RandomPassword -Length 12
        $Utilisateur | Add-Member -MemberType NoteProperty -Name "MotDePasse" -Value $UtilisateurMotDePasse -Force

        New-ADUser -Name "$UtilisateurNom $UtilisateurPrenom" `
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -GivenName $UtilisateurPrenom `
                    -Surname $UtilisateurNom `
                    -SamAccountName $UtilisateurLogin `
                    -UserPrincipalName "$UtilisateurLogin@mycompany.local" `
                    -EmailAddress $UtilisateurEmail `
                    -Title $UtilisateurFonction `
                    -Path "OU=utilisateurs,DC=mycompany,DC=local" `
                    -AccountPassword (ConvertTo-SecureString $UtilisateurMotDePasse -AsPlainText -Force) `
                    -ChangePasswordAtLogon $true `
                    -Enabled $true

        Write-Output "Création de l'utilisateur : $UtilisateurLogin ($UtilisateurNom $UtilisateurPrenom)"
    }
}

# Exporter le CSV mis à jour
$CSVData | Export-Csv -Path $CSVFile -Delimiter ";" -Encoding UTF8 -NoTypeInformation
```

le fichier *suppression.csv* du disque réseau contient les logins des utilisateurs à éffacer:
exemple;
```
Login
F.Duchene
```

Ensuite le script de suppression est assez simple, il ressemble au script *disable.ps1* créer auparavant.
```
# Chemin vers le fichier CSV
$CSVFile = "\\Net01-server\hr\suppression.csv"

# Importer les données depuis le fichier CSV
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

# Boucle à travers chaque utilisateur dans le fichier CSV
foreach ($Utilisateur in $CSVData) {
    # Nom d'utilisateur
    $UtilisateurLogin = $Utilisateur.Login

    # Vérifier si l'utilisateur existe dans l'AD
    if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurLogin}) {
        # Supprimer l'utilisateur de l'AD
        Remove-ADUser -Identity $UtilisateurLogin -Confirm:$false

        Write-Output "Suppression de l'utilisateur : $UtilisateurLogin"
    } else {
        Write-Warning "L'identifiant $UtilisateurLogin n'existe pas dans l'AD."
    }
}
```


## Automatisation des scripts

Dans cet étape nous allons automatiser le script permettant de créer un ou plusieurs utilisateurs d'après un fichier csv. Le but est que ce script tourne toute les heures quand la machine windows-server est allumée pour mettre à jour les utilisateurs si certains utilisateurs ont été ajoutés. Pour faire cela il va falloir créer une tâche dans windows-server. Cet étape est la même que dans le labo3 mais des étapes sont tout de même différents pour les chemins des fichiers.

Nous allons créer deux tâches: create-HR et delete-HR. La démonstration ici est a répétée pour delete-HR.

<details>
<summary>1. Lancer l'application task scheduler qui permet d'organiser et de prédefinir des taches. en executant les touches <em>windows+R</em> et en tapant <em>taskschd.msc</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/aeeb5dea-a1f4-45ea-8979-a1c792f01421)

</details>

<details>
<summary>2. CLic droit sur Task Scheduler et cliquer sur <em>Create Task...</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/54200639-add6-4415-8226-92d343c8ea5e)

</details>

<details>
<summary>3. Dans l'onglet général, informer le nom de la tâche et la déscription. Il ne faut pas oublier de cocher la case <em>Run wether user is logged or not</em> et cocher en dessous la case <em>Run with highest privileges</em>. Sélectionner la version windows-server 2022 sur la ligne <em>configure for</em>. N'oubliez pas de nommer la tâche par create-HR ou suppression-HR </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/30d52bfd-b693-4e33-8863-3e2119f02528)

</details>


<details>
<summary>4. Dans l'onglet <em>Trigger</em>, Cliquer sur <em>New Trigger</em> et sélectionner <em>At startup</em> dans la liste déroulante</em> afin que  la tâche se lance au démarrage du serveur. Pour que la tâche se lance toutes les heures, il faut sélectionner <em>repeat task every: 1 hour</em> et ensuite <em>for duration: indefinitely</em>. Dernièrement il faut s'assurer que la case <em>Enabled</em> est cochée pour que la tâche soit activée. </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/3a86a420-fad3-4e48-8df3-8295f98e8258)

</details>

<details>
<summary>5. Dans l'onglet <em>Actions</em>  sélectionner l'action <em>Start a program</em>. En dessous, sélectioner le chemin de l'applicatoon powershell qui devrait être <em>C:\\Windows\System32\WindowsPowerShell\v1.0\PowerShell</em>. Au niveau des arguments, AJoutez le chemin du script powershell <em>create-HR.ps1</em>. Sur la ligne <em>Start in (optional)</em>, sélectionner le chemin du dossier du script</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/55dc7f59-4c2e-43af-a2dd-462320b63140)

</details>

### Vérification
Pour tester le lancement du script, il est possible de <em>run</em> la tâche directement et d'ajouter des utilisateurs dans le fichier csv pour vérifier que les utilisateurs sont créer après le lancement de la tâche.

Ici on test de changer les valeurs du csv depuis un utilisateur du groupe HR. Si lors du lancement des scripts après lancement les utilisateurs effacé et créers sont présent/éffacé l'opération est réussie.

# 4. Aller plus loin  
## Lorsque vous définissez les droits NTFS sur un dossier ou un fichier, il est possible
de donner des accès en lecture seule, en lecture et écriture ainsi qu’un ‘full access’.
Quelle est la différence entre ces trois niveaux de privilèges? 

Les droits NTFS sur un dossier déterminent les actions qu'un utilisateur peut effectuer sur ce fichier ou dossier. La différence principale réside dans l'étendue des actions permises.

Lecture seule : Les utilisateurs ayant ce niveau de privilège peuvent uniquement lire le contenu du fichier ou du dossier. Ils ne peuvent pas apporter de modifications, les supprimer ou en créer de nouveaux à l'intérieur.

Lecture et écriture : Les utilisateurs peuvent lire le contenu du fichier et aussi le modifier. Cela signifie qu'ils peuvent éditer un document texte, ajouter des fichiers à un dossier ou supprimer des éléments existants.

Contrôle total (Full Access) : Ce niveau de privilège accorde tous les droits possibles sur le fichier. Les utilisateurs avec ce niveau de permission peuvent lire, écrire, modifier, supprimer, changer les autorisations et même changer les propriétés du fichier.

Ces distinctions permettent de contrôler les accès aux données et d'éviter des modifications non désirées ou des suppressions accidentelles.
 
## Il est possible de paramétrer le partage de fichiers au travers de l’explorateur de fichier Windows ou du gestionnaire de serveur. Quel est la différence entre ces deux méthodes?

Les deux méthodes permettent de réaliser des actions similaires et diffèrent principalement sur leur portée et leur approche.

Explorateur de fichiers : Il permet de partager des dossiers ou des fichiers directement à partir de l'interface graphique de Windows. Vous pouvez faire un clic droit sur un dossier ou fichier, accéder aux propriétés, puis choisir l'onglet "Partage" pour définir les autorisations de partage avec d'autres utilisateurs sur le réseau. C'est une méthode plus simple pour définir le partage de fichiers.

Gestionnaire de serveur : Il est davantage destiné aux administrateurs système. Le Gestionnaire de serveur offre des fonctionnalités avancées pour gérer plusieurs aspects d'un serveur Windows comme le partage de fichiers, les stratégies de groupe et les services de rôles. Il offre une vue plus complète sur les partages de fichiers sur le réseau, permettant une gestion plus aisé des autorisations.

L'Explorateur de fichiers est plus adapté pour l'utilisation quotidienne des utilisateurs lambdas, tandis que le gestionnaire de serveur est mieux adapté pour une gestion détaillée des partages de fichiers au sein de réseaux d'entreprise plus vastes. Savoir lequel utiliser dépendra du degré de complexité requis pour la gestion des partages de fichiers.