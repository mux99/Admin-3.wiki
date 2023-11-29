# Exécution automatique du script  
Maintenant que les membres de l’équipe HR sont capables d’accèder aux fichiers
creation.csv et suppression.csv et d’en modifier le contenu, il va être nécessaire d’utiliser
ces fichier pour créer/supprimer automatiquement les utilisateurs associés.  
• Validez que vos script fonctionnent avec leur fichier csv associés.  
• Paramètrez votre Active Directory pour lancer les script de création et de
suppression d’utilisateurs automatiquement toutes les heures sur base du contenu
des fichiers présents dans le dossier partagé.  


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

Explorateur de fichiers : L'Explorateur de fichiers permet de partager des dossiers ou des fichiers directement à partir de l'interface graphique de Windows. Vous pouvez faire un clic droit sur un dossier ou fichier, accéder aux propriétés, puis choisir l'onglet "Partage" pour définir les autorisations de partage avec d'autres utilisateurs sur le réseau. C'est une méthode plus simple pour définir le partage de fichiers.

Gestionnaire de serveur : Ce logiciel est davantage destiné aux administrateurs système. Le Gestionnaire de serveur offre des fonctionnalités avancées pour gérer plusieurs aspects d'un serveur Windows comme le partage de fichiers, les stratégies de groupe et les services de rôles. Il offre une vue plus complète sur les partages de fichiers sur le réseau, permettant une gestion plus aisé des autorisations.

L'Explorateur de fichiers est plus adapté pour l'utilisation quotidienne des utilisateurs lambdas, tandis que le gestionnaire de serveur est mieux adapté pour une gestion détaillée des partages de fichiers au sein de réseaux d'entreprise plus vastes. Savoir lequel utiliser dépendra du degré de complexité requis pour la gestion des partages de fichiers.