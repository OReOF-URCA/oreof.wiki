# Fonctionnalités

## Saisie de l'offre de formation

L'offre de formation se décompose en deux parties principales : L'offre accréditée (Licence, Master, BUT, LPro, ...), qui suivent des règles et des contraintes prédéfinies, et l'offre hors accréditation (DU, DAEU, ...) qui peuvent avoir des structures plus libres.

### Offre accréditée

* La saisie d'une formation est liée au type de diplôme, qui impose la structure. La structure est fixe das sa hiérarchie, mais peut contenir plusieurs éléments à chaque niveau. Des règles de validité devront s'appliquer. Certains de ces éléments (ex. UE ou EC, pourront avoir des choix (et donc des noeuds enfants). Il n'y a pas de limite, ni d'UE, ni d'EC sauf mention contraire. Un élément enfant, peut lui même être parent de noeud.

### Offre hors accréditation

* La saisie d'une formation hors accréditation est libre, mais doit respecter certaines contraintes. La structure peut être définie par l'utilisateur, mais doit être cohérente et logique. Les éléments peuvent être ajoutés ou supprimés selon les besoins.

## Droits et utilisateurs

* Les droits d'accès aux différentes fonctionnalités de l'application sont gérés par des rôles et des permissions. Le système ne se base pas uniquement sur les rôles de symfony, trop restrictifs, mais sur des droits plus fins. Chaque utilisateur peut se voir attribuer un ou plusieurs rôles, et chaque rôle peut avoir des permissions spécifiques. Les rôles et permissions sont configurables par l'administrateur de l'application.
* Les rôles et permissions peuvent dépendre des différents niveaux dans l'application.

### Les niveaux de l'application

* Etablissement : Le niveau le plus haut, qui regroupe toutes les composantes et utilisateurs d'un établissement.
* Composante : Le niveau intermédiaire, qui regroupe les formations et utilisateurs d'une composante.
* Formation : Le niveau le plus bas, qui regroupe les parcours et les fiches EC/matières d'une formation.
* Parcours : Le niveau sous-formations, qui regroupe les fiches EC/matières d'un parcours.
* Fiches EC/matières : Le niveau le plus bas, qui regroupe les informations sur chaque unité d'enseignement.
* Fiches EC - Hors diplômes : 

### Droits d'accès aux fonctionnalités

* MANAGE : gestion et validation
* SHOW : consultation
* EDIT : modification

### Périmètre des droits

* ALL : droits sur l'ensemble du niveau sur lequel il s'applique
* MY : droits sur les éléments dont l'utilisateur est responsable (ex. responsable de formation, responsable de composante, ...)

## Exports