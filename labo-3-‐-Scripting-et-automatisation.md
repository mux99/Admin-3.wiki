## Creation de scripts
La création des scripts est éffectuée en powershell pour rendre facile l'intégration à windows server et éviter l'installation de python et packages supplémentaires. Une possibilitée est d'installer un éditeur de texte tel que *Visual studio code* ou *sublim text* afin de rendre plus estétique la configuration de vos codes.

<details>
<summary>Voici les dossiers et fichiers à créer dans un dossier <em>/Scripts</em> de votre PC (C:\Scripts)</summary>


![image](https://github.com/mux99/Admin-3/assets/92318644/bacc3689-3fca-46b2-835c-33b5649e16a3)
</details>

### Créer automatiquement des comptes utilisateurs Active Directory
Le but est de créer automatiquement des comptes utilisateurs d'après un CSV en donnant le Nom, Prenom et la fonction de la personne.
Le mot de passe sera ensuite généré aléatoirement et l'utilisateur devra le changé à sa première connexion. Le nom d'utilisateur de la personne sera généré d'après l'initiale de son prénom et son nom de famille.

Premièrement il faut créer un fichier powershell <em>create.ps1</em> ou l'on créer les différents utilisateurs s'ils ne sont pas déja créer dans l'ADUC <em>utilisateurs</em>. Ils sont dans le dossiers <em>create-users</em>

**create.ps1**
```
$CSVFile = "C:\Scripts\create-users\create.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

# Generate password with special characters and length = 12
function Generate-RandomPassword {
    param (
        [int]$length
    )

    $upperCaseChars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
    $lowerCaseChars = 'abcdefghijklmnopqrstuvwxyz'
    $numericChars = '0123456789'
    $specialChars = '!,:§&-*=+<>'

    $password = ''

    # password requirements
    $password += $upperCaseChars | Get-Random -Count 1
    $password += $lowerCaseChars | Get-Random -Count 1
    $password += $numericChars | Get-Random -Count 1
    $password += $specialChars | Get-Random -Count 1

    # Generate other characters at the end of the password
    $remainingLength = $length - 4
    $validChars = $upperCaseChars + $lowerCaseChars + $numericChars + $specialChars
    $random = 1..$remainingLength | ForEach-Object { Get-Random -Maximum $validChars.Length }
    $password += -join ($random | ForEach-Object { $validChars[$_] })

    # Mix characters
    $password = -join ($password.ToCharArray() | Get-Random -Count $password.Length)

    # Make sur of the length
    $password = $password.Substring(0, $length)

    return $password
}

Foreach($Utilisateur in $CSVData){

    $UtilisateurPrenom = $Utilisateur.Prenom
    $UtilisateurNom = $Utilisateur.Nom
    $UtilisateurLogin = ($UtilisateurPrenom).Substring(0,1) + "." + $UtilisateurNom
    $UtilisateurEmail = "$UtilisateurLogin@mycompany.local"
    $UtilisateurFonction = $Utilisateur.Fonction

    # User exist in the AD ?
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
                    # login
                    -UserPrincipalName "$UtilisateurLogin@mycompany.local" `
                    -EmailAddress $UtilisateurEmail `
                    -Title $UtilisateurFonction `
                    # Path to the OU
                    -Path "OU=utilisateurs,DC=mycompany,DC=local" `
                    -AccountPassword (ConvertTo-SecureString $UtilisateurMotDePasse -AsPlainText -Force) `
                    -ChangePasswordAtLogon $true `
                    -Enabled $true

        Write-Output "Création de l'utilisateur : $UtilisateurLogin ($UtilisateurNom $UtilisateurPrenom)"
    }
}

# Export CSV
$CSVData | Export-Csv -Path $CSVFile -Delimiter ";" -Encoding UTF8 -NoTypeInformation
```

Il faut ensuite un fichier <em>create.Ccsv</em> avec les valeurs demandées divisées par le caractère <em>""</em>. il permettra de créer les users ajouté s'ils n'existent pas déja.

**create.csv**:
```
"Prenom";"Nom";"Fonction";"MotDePasse"
"Simon";"Moers";"Directeur";
"Julien";"Meire";"Architecte";
"Maxime";"Dourov";"Developpeur";
"Jonas";"Gendebien";"Engineer";
"Fabrice";"Duchene";"Comptable,";
```

### Désactiver automatiquement des comptes utilisateurs AD
L'objectif est de rendre facile et permettre de désactiver des comptes utilisateurs en grande quantité d'après un fichier *csv* en une fois. Il sera possible aussi de faire l'inverse via un deuxième script powershell.

Le script permettant de désactiver des comptes utilisateurs AD est nommé <em>disable.ps1</em> et le fichier csv est <em>disable.csv</em> dans le dossier <em>disable-users</em>.

**disable.ps1**
```
# Path to CSV
$CSVFile = "C:\Scripts\disable-users\disable.csv"

# Import CSV data
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

foreach ($Utilisateur in $CSVData) {

    # Nom d'utilisateur
    $UtilisateurLogin = $Utilisateur.Login

    # Verify if user in AD
    if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurLogin}) {
        # Disable account
        Disable-ADAccount -Identity $UtilisateurLogin

        Write-Output "Désactivation de l'utilisateur : $UtilisateurLogin"
    } else {
        Write-Warning "L'identifiant $UtilisateurLogin n'existe pas dans l'AD."
    }
}
```

Le fichier <em>disable.csv</em> contient les login à désactiver

**disable.csv**
```
Login
```

### Débloquer facilement le compte d’un utilisateur ayant dépassé le nombre de tentatives de login erroné
Dans le cas ou un utilisateur tente trop de mot de passse érroné, il est préférable de créer un script permettant de débloqué facilement cet utilisateur sans vérifier les logs pour s'assurer qu'il a tenté de se connecter en vain. il suffira d'encoder le/les login(s) de(s) l'utilisateur(s) dans le fichier csv et lancer le script pour qu'il puisse être débloqués.

Le fichier powershell <em>unlock.ps1</em> et le fichier <em>unlock.csv</em> se trouvent dans le dossier <em>unlock-users</em>

**unlock.ps1**
```
# Path to CSV
$CSVFile = "C:\Scripts\unlock-users\unlock.csv"

# Import CSV data
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

foreach ($Utilisateur in $CSVData) {
    $UtilisateurLogin = $Utilisateur.NomUtilisateur

    # Get user
    $utilisateur = Get-ADUser -Filter {SamAccountName -eq $UtilisateurLogin} -Properties BadPwdCount,LockedOut

    # Verify account is locked
    if ($utilisateur.LockedOut -and $utilisateur.BadPwdCount -ge 3) {
        Write-Output "Le compte utilisateur $UtilisateurLogin est actuellement verrouillé."

        # unlock account
        Unlock-ADAccount -Identity $UtilisateurLogin
        Write-Output "Le compte utilisateur $UtilisateurLogin a été débloqué."
    } else {
        Write-Output "Le compte utilisateur $UtilisateurLogin n'est pas verrouillé ou n'a pas dépassé le nombre d'échecs autorisé."
    }
}
```

**unlock.csv**
```
NomUtilisateur
``` 

### Modifier automatiquement des informations sur des comptes utilisateur
Pour mettre à jour des informations de compte utilisateur, il est nécessaire de créer un fichier CSV avec les différentes informations à mettre à jour. Le mot de passe peut être changé via ce script.

Nous avons pour celaun fichier powershell <em>modify.ps1</em> et un fichier <em>modify.csv</em> qui permet de renseigner l'utilisateur et modifier les valeurs (nom d'utilisateur, Déscription, Bureau, Téléphone et mot de passe) .

**modify.ps1**
```
# Path to CSV
$CSVFile = "C:\Scripts\modify users\modify.csv"

# Import data from CSV
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

foreach ($Utilisateur in $CSVData) {
    $UtilisateurLogin = $Utilisateur.NomUtilisateur
    $UtilisateurAD = Get-ADUser -Filter {SamAccountName -eq $UtilisateurLogin}

    # If user exists
    if ($UtilisateurAD) {
        Update differents values
        if ($Utilisateur.Description) {
            Set-ADUser -Identity $UtilisateurLogin -Description $Utilisateur.Description
            Write-Output "Description mise à jour pour $UtilisateurLogin"
        }
        if ($Utilisateur.Bureau) {
            Set-ADUser -Identity $UtilisateurLogin -Office $Utilisateur.Bureau
            Write-Output "Bureau mis à jour pour $UtilisateurLogin"
        }
        if ($Utilisateur.Telephone) {
            Set-ADUser -Identity $UtilisateurLogin -OfficePhone $Utilisateur.Telephone
            Write-Output "Numéro de téléphone mis à jour pour $UtilisateurLogin"
        }
        if ($Utilisateur.MotDePasse) {
            Set-ADAccountPassword -Identity $UtilisateurLogin -NewPassword (ConvertTo-SecureString -AsPlainText $Utilisateur.MotDePasse -Force) -Reset
            Write-Output "Mot de passe mis à jour pour $UtilisateurLogin"
        }
    } else {
        Write-Warning "L'utilisateur $UtilisateurLogin n'a pas été trouvé dans Active Directory."
    }
}
```

**modify.csv**
```
NomUtilisateur;Description;Bureau;Telephone;MotDePasse
```

## Vérifications
<details>

<summary>Pour vérifier chaques étapes, il suffit de se rendre dans l'application <em>Active Directory and Computers</em> et tester les différents scripts en les lancant et ensuite ajouter ou changer des valeurs pour observer qu'il fonctionne.</summary>


exemple: création d'utilisateurs via le script:

![image](https://github.com/mux99/Admin-3/assets/92318644/09d51509-224f-44b1-9af1-21ef3140cb33)

</details>

## Automatisation
Dans cet étape nous allons automatiser le script permettant de créer un ou plusieurs utilisateurs d'après un fichier csv. Le but est que ce script tourne toute les heures quand la machine windows-server est allumée pour mettre à jour les utilisateurs si certains utilisateurs ont été ajoutés. Pour faire cela il va falloir créer une tâche dans windows-server.

<details>
<summary>1. Lancer l'application task scheduler qui permet d'organiser et de prédefinir des taches. en executant les touches <em>windows+R</em> et en tapant <em>taskschd.msc</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/aeeb5dea-a1f4-45ea-8979-a1c792f01421)

</details>

<details>
<summary>2. CLic droit sur Task Scheduler et cliquer sur <em>Create Task...</em></summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/54200639-add6-4415-8226-92d343c8ea5e)

</details>

<details>
<summary>3. Dans l'onglet général, informer le nom de la tâche et la déscription. Il ne faut pas oublier de cocher la case <em>Run wether user is logged or not</em> et cocher en dessous la case <em>Run with highest privileges</em>. Sélectionner la version windows-server 2022 sur la ligne <em>configure for</em> </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/30d52bfd-b693-4e33-8863-3e2119f02528)

</details>


<details>
<summary>4. Dans l'onglet <em>Trigger</em>, Cliquer sur <em>New Trigger</em> et sélectionner <em>At startup</em> dans la liste déroulante</em> afin que  la tâche se lance au démarrage du serveur. Pour que la tâche se lance toutes les heures, il faut sélectionner <em>repeat task every: 1 hour</em> et ensuite <em>for duration: indefinitely</em>. Dernièrement il faut s'assurer que la case <em>Enabled</em> est cochée pour que la tâche soit activée. </summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/eb115e22-f7a3-4554-8625-2ba1b0e911af)

</details>

<details>
<summary>5. Dans l'onglet <em>Actions</em>  sélectionner l'action <em>Start a program</em>. En dessous, sélectioner le chemin de l'applicatoon powershell qui devrait être <em>C:\\Windows\System32\PowerShell\v1.0\PowerShell</em>. Au niveau des arguments, AJoutez le chemin du script powershell <em>create.ps1</em>. Sur la ligne <em>Start in (optional)</em>, sélectionner le chemin du dossier du script</summary>

![image](https://github.com/mux99/Admin-3/assets/92318644/bbe8e225-0334-4c37-ba39-dc752dee41d5)

</details>

### Vérification
Pour tester le lancement du script, il est possible de <em>run</em> la tâche directement et d'ajouter des utilisateurs dans le fichier csv pour vérifier que les utilisateurs sont créer après le lancement de la tâche.

## Auteurs
Auteurs : Simon Moers


