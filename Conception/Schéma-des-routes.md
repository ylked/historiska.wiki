# Navigation
| Route name | URL| HTTP Verb | Description |
| ------ | ------ | ------ | ------ |
| Index  | `/`      | GET | Affiche la page d'accueil |
| Login  | `/login` | GET | Affiche le formulaire de connexion |
| Logout | `/logout` | GET | Redirige l'utilisateur vers la page de connexion |
| Register | `/register` | GET | Affiche le formulaire d'inscription |
| Profil | `/account`| GET | Affiche les informations du compte utilisateur |
| Activate Account | `/account/activate` | GET | Affiche le message pour activer le compte utilisateur |
| Activate Account by link | `/account/activate/:code` | GET | Affiche la page d'activation du compte via le lien de l'e-mail |
| Forget Pass | `/password/forget` | GET | Affiche le formulaire de réinitialisation du mot de passe |
| New pass | `/account/recovery/:token` | GET | Affiche le formulaire pour configurer un nouveau mot de passe après l'avoir oublié |
| Collection | `/collection` | GET | Affiche la collection de cartes de l'utilisateur |
| Enter card transfer code | `/code` | GET | Affiche le formulaire permettant d'entrer le code de transfert |
| Reward pack | `/reward` | GET | Affiche le pack à ouvrir si pas encore ouvert |
| 404 Not Found | `/404` | GET| Affiche la page d'error 404 |
| :warning: Print | `/collection/print` | GET | Exporte les cartes dans un format imprimable (:warning: cette route n'a pas été implémentée) |
| :warning: Player Ranking | `/ranking` | GET | Affiche le classement des joueurs (:warning: cette route n'a pas été implémentée)|

# Requête
La liste détaillée des routes pour effectuer les requêtes sur l'API se trouve sous [Documentation API REST](https://gitlab-etu.ing.he-arc.ch/isc/2023-24/niveau-3/3281.1-projet-p3-hes-ete-il/gr-4-historiska/historiska/-/wikis/Conception/Documentation-API-REST)
