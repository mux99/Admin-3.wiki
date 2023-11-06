## Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?
### Qu'est-ce?
Les OUs sont principalement associées à la gestion des ressources et des utilisateurs au sein d'un domaine ou d'un répertoire, comme le service Active Directory de Microsoft, le service OpenLDAP, ou d'autres solutions similaires.

Plus précisément, une unité organisationnelle est un conteneur dans un domaine Microsoft Active Directory qui peut contenir des utilisateurs, des groupes et des ordinateurs. Elle permet de classer les objets pour simplifier l'administration du domaine et d'appliquer des paramètres à un ensemble spécifique d'utilisateurs. Par défaut, tous les utilisateurs sont placés dans l'unité organisationnelle racine.

Il est la plus petite unité par laquelle un administrateur peut affecter des paramètres de stratégie de groupe ou des autorisations de compte.

### Son utilisation

En fonction des besoins et de la structure de l'entreprise, une OU sera utilisée d'une certaine manière. Qu'elle soit basée sur le projet, structure ou sécurité, une OU est flexible et permettra de répondre à nos attentes.

L'objectif d’une unité organisationnelle est de déléguer les tâches d’administration et les droits sur les objets d’Active Directory. Les OU sont des conteneurs administratifs. Elles contiennent des objets ayant les mêmes besoins administratifs.

Elles permettent d'organiser les objets, tels que les utilisateurs, les groupes, les ordinateurs et les imprimantes de manière hiérarchique au sein d'un domaine. La hiérarchie est basée sur la structure organisationnelle de l'entreprise, ce qui facilite la gestion.

Les OUs sont utilisées pour appliquer des stratégies de groupe aux objets qu'elles contiennent. Ces stratégies de groupe sont des paramètres de configuration qui peuvent être utilisés pour définir des politiques de sécurité, des paramètres du système d'exploitation et d'autres règles au niveau de l'OU. En organisant les objets en OUs, il est plus facile de rechercher et de localiser des objets dans l'annuaire.

Il est possible de déléguer des autorisations de gestion sur des parties spécifiques de l'annuaire. Par exemple, un administrateur peut se voir accorder des droits de gestion uniquement sur une OU particulière sans avoir accès à l'ensemble du domaine. On utilise cela pour répartir les responsabilités. 

On peut créer une représentation de notre structure organisationnelle au sein de l'annuaire, très utile pour faire du reporting et de la gestion.

### Conclusion
Les unités organisationnelles sont des composantes permettant d'organiser, de gérer et de sécuriser les objets et les ressources au sein d'un réseau informatique variable en fonction de la structure de l'organisation.


## Qu’est-ce qu’une GPO? A quoi ça sert ?
### Globalement, c'est quoi
GPO signifie <em>Group Policy Objects</em>. Une GPO c'est en fait une fonctionnalité qui va permettre la gestion de la sécurité et de la configuration Windows. Ceci est principalement utilisée dans les environnements réseau d'entreprise. 
Les GPO vont permettre aux admins réseaux de définir des règles, des paramètres et des restrictions pour les users et les PC au sein d'un environnement Windows. 

Les GPO vont donc simplifier la gestion réseau, assurer la cohérence et renforcer la sécurité dans un environnement informatique d'entreprise.
<em>"Elles permettent de définir une configuration cible de sécurité et d’installation pour l’ensemble du parc."</em> (4)

### Pourquoi utiliser un GPO
Les différentes raisons d'utiliser une GPO sont:
- **Une gestion centralisée**: Ils permettent une gestion centralisée des politiques, paramètres et configurations pour les utilisateurs et les ordinateurs d'un domaine Windows. Ca veut dire que les admins vont définir des règles une fois au niveau du domaine, et elles seront automatiquement appliquées à tous les membres du domaine.
"Chaque stratégie dispose de ses propres paramètres, définis par l'administrateur système, et qui seront appliqués ensuite à des postes de travail, des serveurs ou des utilisateurs." (1)
- **La sécuritée**: Les GPO peuvent être utilisés pour mettre en œuvre des politiques de sécurité robustes. Par exemple, ils peuvent exiger des mots de passe forts, de limiter l'accès à certaines ressources (qui sont sans doute sensibles), de chiffrer les données, etc...
- **Moins de perte de temps**: La gestion/mise en place des systèmes et utilisateurs prend  un certain temps. Le fait de pouvoir "synchroniser" tout ca permet aux admins de se concentrer sur des tâches plus critiques.
- **Réduction des Erreurs** : En centralisant la gestion, on réduit les risques d'erreurs humaines. A la place de configurer chaque ordi manuellement, les admins peuvent définir des "règles" une fois et les appliquer.
- **Déploiement de logiciels**: On peut automatiser le déploiement de logiciels sur les ordinateurs du réseau. Grace à ca on facilite la gestion des apps et mises à jour logicielles.
### Les types de GPO
1. En local, stratégie de groupe locale : Chaque PC Windows à sa propre stratégie de groupe locale, qui peut être config localement sur le pC. Cependant, elle est généralement utilisée pour des configurations spécifiques à un seul ordinateur et ne s'applique pas à l'ensemble du domaine. elle n’affecte que le poste de travail sur lequel elle se trouve (1)

2. Stratégie de groupe au niveau du site : Les GPO peuvent avoir des sites <em>Active Directory</em>. Ses paramètres affectent tous les comptes d’utilisateur et d’ordinateur de ce site spécifique, quel que soit le domaine ou l’OU auquel appartiennent les comptes. Cette démarche se base sur le sous-réseau IP dont l’ordinateur de l’utilisateur fait partie et qui est configuré à l’aide des sites et services Active Directory. (6)

3. Stratégie de groupe au niveau du domaine :  il affecte tous les utilisateurs et tous les ordinateurs du domaine, dans toutes les OU qui se situent à un niveau inférieur.

4. Stratégie de groupe au niveau d'une unité d'organisation (OU) : Les GPO peuvent être liées à une OU spécifique.
Dans ce cas, il affecte tous les utilisateurs et ordinateurs de cette OU et toutes les OU en dessous (qui sont appelées OU enfants ou sous-OU).
### Conclusion
En somme, les GPO facilitent la gestion des configurations système, des applications et des paramètres utilisateur dans un environnement Windows, ce qui contribue du coup à une meilleure organisation, une sécurité et une bonne efficacité dans l'entreprise.

## Dans les User Groups, quelle est la différence entre un Security Group et un Distribution group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?

### C'est quoi
Les groupes rassemblent des object d'active directories comme des ordinateurs, des utilisateurs ou d'autres groupes. On utilise les groupes pour aider l'administration de réseaux informatiques en facilitant l'attribution de privilèges et en gérant le partage d'informations.

Il existe plusieurs types de groupes, des groupes locaux (qui ne sont pas abordés dans cette section) des groupes de distribution et des groupes de sécurité. Ces groupes sont utilisés à des fins différentes en fonction des besoins. Tous les groupes ont aussi un scope, qui détermine le type d'objet que le groupe peut contenir ainsi que le type de groupe dont il peut faire partie.

### Différence entre security et distribution groups

De manière générale, les security groups sont utilisés pour gérer l'attribution de privilèges et l'accès à des ressources partagées. Les utilisateurs étant membre d'un security group auront les privilèges et accès liés à ce groupe.

Les distribution groups sont utilisés pour envoyer des mails aux membres du group sans avoir à les encoder manuellement.

### Groupe scope

En plus d'un type distribution ou security, les groupes sont aussi attribués un scope qui va contrôler ce que le groupe peut contenir et ce qui peut contenir le groupe. Le scope gère aussi en quoi l'on peut le convertir. Il existe trois scopes différents, Universel, Global et domaine local.

### Scope domaine local
Le scope de domain local est limité à son propre domaine. L'objectif principal d'un scope domaine local est d'assigner des permissions aux ressources locales.

peut-être membre d'un groupe de domaine local :
- Objects venant du même domaine
- Groupes global du même domaine
- Groupes universel d'autre domaines

### Scope global
Le scope global peut être membre d'un groupe avec un scope domaine local ou universel de n'importe quel autre domaine.
Dans le groupe de scope global on ne peut que ajouter des utilisateurs venant du même domaine où le groupe a été crée.

### Scope universl
Le scope universel, comme le scope global, peut être membre d'un groupe avec un scope domaine local ou univesel venant de n'importe quel autre demaine. Mais avec le scope univesel, on peut ajouter des utilisateurs venant de n'importe quel domaine, pas seulement celui dans lequel le groupe a été crée.

Avec ce scope, on peut définir des rôles et gérer des resources réparties sur plusieurs domaines.

Les groups universels sont publiés dans les "global catalogs"

## Sources
### Q1
1. discussion sur un forum developpez.com d'avril 2007. https://www.developpez.net/forums/d536964/systemes/windows/windows-serveur/faire-difference-entre-groupe-unite-d-organisation/, consulté le 9/10/2023
2. Unité organisationnelle, Dernière mise à jour: 2021-03-06, auteur inconnu, https://www.ibm.com/docs/fr/sig-and-i/5.2.3?topic=model-organization-unit, consulté le 9/10/2023
3. Page wikipédia sur l'unité organisationnelle, https://fr.wikipedia.org/wiki/Unit%C3%A9_organisationnelle, consulté le 9/10/2023
4. [AD DS] Les unités d’organisations, Soumis par philippe le mer, 01/03/2023 - 06:27, https://pbarth.fr/node/509, consulté le 9/10/2023
5. Active Directory – Unité d’Organisation, publié par cybersecuritefrance, octobre 24, 2014, https://blog.devensys.com/2014/10/24/active-directory-unite-dorganisation/, consulté le 9/10/2023

### Q2
1. [Qu’est-ce qu’une stratégie de groupe ou GPO ?](https://www.it-connect.fr/chapitres/quest-ce-quune-strategie-de-groupe-ou-gpo/), Florian Burnel, 2015, consulté le 09/10/2023 à 19h30
2. [Stratégie de groupe](https://fr.wikipedia.org/wiki/Strat%C3%A9gie_de_groupe),  Wikipedia, 12 décembre 2022, consulté le 10/10/2023 à 12h40
3. [Qu'est-ce qu'une GPO](https://wiki-tech.io/Microsoft/Windows-Server/GPO), Wiki-tech, 2023, consulté le 10/10/2023 à 12h47
4. [A propos de GPO](https://samba.tranquil.it/doc/fr/samba_fundamentals/about_gpo.html), Samba-ad, 2022, consulté le 10/10/2023 à 13H13
5. [Zoom sur les stratégies de groupes](https://neptunet.fr/gpo/), Admin, 29 aout 2019, consulté le 10/10/2023 à 13h17
6. [Que sont la stratégie de groupe et les objets de stratégie de groupe (GPO) ?](https://blog.netwrix.fr/2020/09/02/que-sont-la-strategie-de-groupe-et-les-objets-de-strategie-de-groupe-gpo/), Thomas Limpens, 17 octobre 2022, consulté le 10/10/2023 à 13h30
7. [Créer une stratégie de mot de passe via GPO et PSO : le tuto complet !](https://www.appvizer.fr/magazine/services-informatiques/securite-informatique/gpo-mot-de-passe), Jennifer Montérémal, 25/07/2022, consulté le 10/10/2023 à 14h

### Q3
1. https://www.youtube.com/watch?v=Pq7ImLexsTE
2. https://www.youtube.com/watch?v=UyGvodJQx_o
3. https://www.youtube.com/watch?v=36r943pahTc
4. https://blog.netwrix.com/2023/04/28/active-directory-security-groups-vs-distribution-groups/
5. https://blog.netwrix.com/2023/05/09/ad-group-types-universal-groups-global-groups-domain-local-groups/
6. https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc755692(v=ws.10)?redirectedfrom=MSDN


## Auteur
Auteurs : Simon Moers, Julien Meire, Gendebien Jonas