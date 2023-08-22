# Schéma des routes
## Navigation
| Route name | URL| HTTP Verb | Description |
| ------ | ------ | ------ | ------ |
| Index  | `/`      | GET | Affiche la page d'accueil |
| Login  | `/login` | GET | Affiche le formulaire de connexion |
| Logout | `/logout` | GET | Redirige l'utilisateur vers la page de connexion |
| Register | `/register` | GET | Affiche le formulaire d'inscription |
| Profil | `/account`| GET | Affiche les informations du compte utilisateur |
| Activate Account | `/account/activate` | GET | Affiche le message pour activer le compte utilisateur |
| Forget Pass | `/account/password/forget` | GET | Affiche le formulaire de réinitialisation du mot de passe |
| Update Pass | `/account/password/update` | GET | Affiche le formulaire de modification du mot de passe |
| Update Mail | `/account/mail/update` | GET | Affiche le formulaire de modification de l'adresse e-mail |
| Cards | `/cards` | GET | Affiche la collection de cartes de l'utilisateur |
| Print | `/cards/print` | GET | Exporte les cartes dans un format imprimable |
| Enter card transfer code | `/code` | GET | Affiche le formulaire permettant d'entrer le code de transfert |
| Reward pack | `/reward` | GET | Affiche le pack à ouvrir si pas encore ouvert |
| Player Ranking | `/ranking` | GET | Affiche le classement des joueurs |

## Requête
| Route name | URL| HTTP Verb | Description |
| ------ | ------ | ------ | ------ |
| Login  | `/login` | POST | Authentification de l'utilisateur |
| Register | `/register` | POST | Créer un nouvel utilisateur |
| Account | `/account` | GET | Informations nécessaires pour le compte utilisateur (nom d'utilisateurm adresse e-mail)|
| Activate Account | `/account/:id/activate` | PUT | Mise à jour du champ d'activation du compte |
| Username | `/account/username` | GET | Récupère le nom d'utilisateur |
| UserMail | `/account/usermail` | GET | Récupère l'adresse e-mail |
| Update Mail | `/account/mail/update` | PUT | Mise à jour de l'adresse e-mail |
| Update Pass | `/account/password/update` | PUT | Mise à jour du mot de passe |
| Card  | `/cards` | GET | Récupère les informations de toutes cartes |
| Cards categories | `/cards/categories` | GET | Récupère toutes les catégories de cartes existantes |
| Transfer card generate | `/cards/:id/transfert/code/generate` | GET | Génère un code de transfert pour la carte |
| Transfer card update | `/cards/:id/transfert/code/update` | PUT | Mise à jour de la propriété de la carte       |
| Transfer card code | `/cards/:id/transfert/code` | GET | Mise à jour de la propriété de la carte |
| Transfer card delete code | `/cards/:id/transfert/code/delete` | DELETE | Suppression du code de transfert de la carte |
| Reward | `/reward/` | POST | Demande s'il y a une récompense |
| Reward opening | `/reward/opening` | PUT | Mise à jour de la récompense (ouverture) |
| Enter code | `/code/add` | PUT | Mise à jour de la propriété de la carte |
