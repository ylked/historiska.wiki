# Application web
## Génération quotidienne de cartes

Chaque jour, à partir d'une heure définie (par exemple minuit), les joueurs auront la possibilité de générer X nouvelles cartes.

Les nouvelles cartes seront générées aléatoirement depuis l'application. Il est donc possible qu'ils possèdent certaines cartes en plusieurs exemplaires.

Si un joueur oublie de générer ses cartes quotidiennes, la génération ne sera pas reportée au lendemain.

## Visualisation de la collection de cartes

La collection détenue par l'utilisateur est présentée sur une page dédiée.

- Lorsqu'une carte est cliquée, elle s'agrandit (par exemple à l'aide d'une fenêtre modale).
- Une fois agrandie, lorsque la carte est survolée, le verso contenant la description est révélé.

## Gestion des utilisateurs

### Inscription

Afin d'utiliser l'application, chaque utilisateur doit créer un compte. Pour ce faire, il faut fournir un nom d'utilisateur, une adresse e-mail valide ainsi qu'un mot de passe sécurisé.

Pour activer le compte, il faut confirmer l'adresse e-mail via un lien ou un code unique (objectif secondaire).

### Connexion

Chaque utilisateur peut se connecter à son compte en fournissant son nom d'utilisateur ou son adresse e-mail, ainsi que son mot de passe.

En cas d'oubli du mot de passe, un e-mail de réinitialisation est envoyé à l'utilisateur. Il est ensuite redirigé vers une page lui permettant de choisir un nouveau mot de passe.

### Profil

Sur sa page de profil, l'utilisateur peut modifier l'adresse e-mail associée à son compte, ainsi que son mot de passe.

## Différentes catégories de cartes

La collection des 40 cartes est divisée en différentes catégories. Chaque catégorie contient un certain nombre de cartes et il faut obtenir toutes les cartes de la catégorie pour la compléter.

## Transfert de la propriété des cartes

Si un joueur possède une carte en plusieurs exemplaires, il pourra activer le transfert de cette carte et un code de partage unique sera généré.

À l'aide de ce code, l'un de ses amis pourra réclamer la carte, ce qui aura pour effet de supprimer la carte du premier inventaire et de l'ajouter au deuxième.

Le nombre de transferts de propriété sera limité à un certain nombre d'opérations par jour et par joueur.

## Impression des cartes possédées

Une fonctionnalité permet à un utilisateur de générer un document au format PDF contenant le visuel de chacune des cartes de sa collection, afin de pouvoir les imprimer.

## Rareté des cartes

Système permettant de modifier le taux de génération de cartes :

* Arbitrairement en définissant des cartes plus rares que d'autres
* En choisissant des catégories plus rares que d'autres (par exemple, les scientifiques sont plus rares que les philosophes)

## Cartes dorées

Pour chaque carte du jeu, il y aura une version "*dorée*" qui aurait une très faible chance de génération aléatoire.

## Classement des joueurs

Affichage d'un classement sur un tableau des leaders avec les joueurs ayant les collections les plus complètes.

# Maquette
[Maquette](https://gitlab-etu.ing.he-arc.ch/isc/2023-24/niveau-3/3281.1-projet-p3-hes-ete-il/gr-4-historiska/historiska/-/wikis/Conception/Maquettes)

# Spécifications techniques
## Architecture
### Front-end
- Framework : Vue.js 3.3.4
- Environnement de développement : Vite.js 4.4.5
- Langage : Typescript 5.0.2

### Back-end
- Framework : Laravel 10.10
- Langage : PHP 8.1

### Base de données
MariaDB 11.0.3

## Plateforme
- Windows
- Linux
- MacOS
