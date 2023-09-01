[[_TOC_]]

## Exemple

<table>
<tr>
<th>GET/POST</th>
<th>

`/<endpoint>`
</th>
</tr>
<tr>
<td>Description</td>
<td>

</td>
</tr>
<tr>
<td>Conditions</td>
<td>

</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```json
{
  "param-n": "a query parameter",
  ...
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "result1": "value1",
    "result2": "value2",
    ...
  },
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 4xx,
  "error": "status code title",
  "message": "error description"
}
```
</td>
</tr>
</table>

---

## Authentification des requêtes

Sur les endpoints sécurisés (icône :closed_lock_with_key: ), il est nécessaire de fournir un token d'authentification valable. Celui-ci peut être obtenu sur `/login` à l'aide des informations d'authentification classiques (nom d'utilisateur/e-mail + mot de passe).

Les tokens d'authentification expirent après **120 minutes**.

Ce token doit être spécifié dans le **header** de la requête, dans le champ `Authorization`. Si le token n'est pas/plus valable, le serveur répond avec le code `401 UNAUTHORIZED`. Il est alors nécessaire de se reconnecter.

Il est possible de vérifier si un token a expiré sur la route `/check/token/` : 

### Vérifier si le token a expiré 

<table>
<tr>
<th>

POST (:closed_lock_with_key:) 
</th>
<th>

`/check/token`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de vérifier si un token a expiré. </td>
</tr>
<tr>
<td>Conditions</td>
<td>Aucune. </td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success" : true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "valid": true/false,
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

## Code d'erreurs communs

### Réponse en cas de token invalide

```json
{
  "success": false,
  "status": 401,
  "error": "UNAUTHORIZED",
  "message": "Invalid token"
}
```

Pour des raisons de simplification, les cas d'échec dû au token invalide ne sont pas précisés dans la documentation ci-dessous.

### Réponse en cas de paramètres manquants ou payload malformé

Si un paramètre requis est manquant ou si le payload est malformé (par exemple JSON invalide), le serveur renvoie le code `400 BAD REQUEST`.

```plaintext
{
  "success": false,
  "status": 400,
  "error": "BAD REQUEST",
  "message": "
    * Invalid JSON 
    * Missing required parameter <param> "
}
```

## Inscription et authentification

### Connexion

La connexion permet d'obtenir un nouveau token d'authentification afin d'effectuer des requêtes sur les endpoints _sécurisés_ (qui nécessitent une connexion valide).

<table>
<tr>
<th>POST</th>
<th>

`/login`
</th>
</tr>
<tr>
<td>Description</td>
<td>Génération d'un nouveau token d'authentification.</td>
</tr>
<tr>
<td>Conditions</td>
<td>Aucune.</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```json
{
  "id": "<username> or <email>",
  "password": "<password>"
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null
  "message": "Login successful. New auth token has been issued."
  "content":
  {
    "token": "<new api token>",
    "expires_at": "<expiration timestamp>",
    "verified": <true>/<false>
  },
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 401,
  "error": "UNAUTHORIZED",
  "message": "incorrect login informations"
}
```
</td>
</tr>
</table>

### Déconnexion

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/logout`
</th>
</tr>
<tr>
<td>Description</td>
<td>Déconnexion de l'application et suppression (invalidation) du token d'authentification</td>
</tr>
<tr>
<td>Conditions</td>
<td>Token existant et valide.</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true
  "status": 200, 
  "error": null,
  "message": "Logout successful"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

### Inscription

<table>
<tr>
<th>POST</th>
<th>

`/register`
</th>
</tr>
<tr>
<td>Description</td>
<td>Inscription à l'application</td>
</tr>
<tr>
<td>Conditions</td>
<td>Aucune.</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```json
{
  "username": "",
  "email": "",
  "password": ""
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "The account has been successfully created",
  "content": 
  {
    "token": "<new token>",
    "expires_at": "<token expiration timestamp>",
    "verified": false
  },
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "
    * Username already taken / 
    * Username contains forbidden characters / 
    * E-mail format is invalid / 
    * Password is too weak / 
    * Password contains forbidden characters"
}
```
</td>
</tr>
</table>

### Vérification de la disponibilité de l'e-mail ou du nom d'utilisateur

<table>
<tr>
<th>GET</th>
<th>

`/availability/username/{username}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Vérifie si le nom d'utilisateur spécifié est déjà utilisé par un autre compte et si le format est valide. Utile au moment de l'inscription.</td>
</tr>
<tr>
<td>Conditions</td>
<td>Aucune.</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "Username availability and validity checked successfully",
  "content":
  {
    "is_available": true/false,
    "is_valid": true/false
  },
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

<table>
<tr>
<th>GET</th>
<th>

`/availability/email/{email}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Vérifie si l'adresse e-mail spécifiée est déjà utilisée par un autre compte et si le format est valide. Utile au moment de l'inscription.</td>
</tr>
<tr>
<td>Conditions</td>
<td>Aucune.</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "E-mail availability and validity checked successfully",
  "content":
  {
    "is_available": true/false,
    "is_valid": true/false
  },
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

### Activation du compte

<table>
<tr>
<th>POST</th>
<th>

`/account/activate/verify/{verification_code}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Déclenche la vérification du compte pour confirmer l'adresse e-mail.</td>
</tr>
<tr>
<td>Conditions</td>
<td>Le compte doit ne pas avoir été vérifié.</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "Account successfully verified"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid verification code"
}
```
</td>
</tr>
</table>

### Renvoi de l'e-mail de confirmation

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/account/activate/resend`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet le renvoi de l'e-mail de confirmation afin d'activer le compte.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Compte pas encore activé
* Dernier e-mail envoyé il y a plus de 2 minutes
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "e-mail sent successfully"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "Account already active"
}
```

```json
{
  "success": false,
  "status": 429,
  "error": "TOO MANY REQUESTS",
  "message": "E-mail sent less than 2 minutes ago"
}
```
</td>
</tr>
</table>

### Mot de passe oublié

<table>
<tr>
<th>POST</th>
<th>

`/forgot`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet d'envoyer un e-mail de récupération du mot de passe</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* E-mail ou nom d'utilisateur valide
* Dernier e-mail de récupération envoyé il y a plus de 2 minutes

**(Pour plus de sécurité, le serveur renvoie `200 SUCCESS` dans tous les cas)**
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```json
{
  "id": "<username> or <e-mail>"
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "If the username or e-mail address exists, an e-mail with instruction to recover your account has been sent to you."
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

### Récupération du compte

<table>
<tr>
<th>POST</th>
<th>

`/recover`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de changer son mot de passe en cas d'oubli via un code temporaire précédemment envoyé par e-mail</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Code de récupération existant et valide (**expiration après 15 minutes**)
* Nouveau mot de passe fort
* Nouveau mot de passe différent du précédent
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```json
{
  "token": "<temporary recovery token>",
  "password": "<new password>"
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "password successfully reset"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": " 
    * New password contains forbidden characters /
    * New password is too weak /
    * New password must be different than current one "
}
```
</td>
</tr>
</table>

## Gestion du compte

### Récupération des informations de l'utilisateur

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/account/get`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de récupérer le nom d'utilisateur et l'e-mail d'un utilisateur</td>
</tr>
<tr>
<td>Conditions</td>
<td>Token existant et valide.</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "username": "<username>",
    "email": "<email>",
    "is_verified": true/false
  },
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

### Mise à jour de l'adresse e-mail

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/account/update/email`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de modifier l'adresse e-mail de l'utilisateur.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Nouvel e-mail pas encore utilisé
* Token existant et valide
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```plaintext
{
  "email": "<new e-mail>"
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "e-mail successfully updated"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": " 
    * E-mail format is invalid / 
    * E-mail is already taken "
}
```
</td>
</tr>
</table>

### Mise à jour du nom d'utilisateur

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/account/update/username`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de modifier le nom d'utilisateur.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Nouveau nom d'utilisateur pas encore utilisé
* Token existant et valide
* Adresse e-mail vérifiée
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```plaintext
{
  "username": "<new username>"
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "username successfully updated"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 400,
  "error": "BAD REQUEST",
  "message": " 
    * Username contains forbidden characters / 
    * Username is already taken "
}
```

```plaintext
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "Account must be verified to change username"
}
```
</td>
</tr>
</table>

### Mise à jour du mot de passe

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/account/update/password`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de mettre à jour le mot de passe de l'utilisateur.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Nouveau mot de passe fort
* Nouveau mot de passe différent du précédent
* <span dir="">Token existant et valide</span>
* <span dir="">Adresse e-mail vérifiée</span>
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```json
{
  "password": "<new password>"
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "password successfully updated"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": " 
    * New password contains forbidden characters /
    * New password is too weak /
    * New password must be different than current one 
    * Account must be verified to change password "
}
```
</td>
</tr>
</table>

### Supprimer le compte

La suppression du compte nécessite une confirmation par e-mail.

#### Demande de suppression

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/account/delete/initiate`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet d'initier la suppression du compte. Un e-mail avec un lien est alors envoyé par e-mail pour valider l'opération.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Compte vérifié
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "An e-mail with a link has been sent to your e-mail address. Click the link to validate the deletion of your account"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "Account must be verified."
}
```
</td>
</tr>
</table>

#### Validation de la suppression

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/account/delete/validate`
</th>
</tr>
<tr>
<td>Description</td>
<td>

Permet de valider la suppression du compte à l'aide du code de confirmation reçu par e-mail.

**La suppression est définitive. Toutes les entités de carte possédées sont perdues et il n'est pas possible de les récupérer. Les codes de partages ne seront plus valides après la suppression**. Toutes les cartes partagées sont conservées si le transfert a effectivement eu lieu avant la suppression.
</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Code de confirmation envoyé il y a moins de 15 minutes
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```json
{
    "token": "<validation token>"
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "The account has been permanently deleted"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid confirmation code."
}
```

<table>
<tr>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "Expired confirmation code"
}
```
</td>
</tr>
</table>

</td>
</tr>
</table>

## Collection de cartes

### Liste des cartes existantes dans le jeu

<table>
<tr>
<th>GET</th>
<th>

`/list/all`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de récupérer la liste de toutes les cartes existantes dans le jeu</td>
</tr>
<tr>
<td>Conditions</td>
<td>Aucune.</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "cards": 
    [
      {
        "id": "<card_id>",
        "name": "<figure_name>",
        "description": "<card_description>",
        "code": "<card_code>",
        "birth": "<birth_year>",
        "death": "<death_year>",
        "img": "<image_path>",
        "category":
        {
          "id": "<category_id>",
          "name": "<category_name>"
        },
        "country":
        {
          "id": "<country_id>",
          "name": "<country_name>"
        }, 
        "continent":
        {
          "id": "<continent_id>",
          "name": "<continent_name>"
        }
      },
      {
        ...
      }
    ]
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

### Liste des cartes possédées

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/collection`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de récupérer la liste de toutes les cartes</td>
</tr>
<tr>
<td>Conditions</td>
<td>Token existant et valide</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "cards": 
    [
      {
        "id": "<card_id>",
        "quantity": {card_quantity},
        "is_gold": true/false,
        "name": "<figure_name>",
        "description": "<card_description>",
        "code": "<card_code>",
        "birth": "<birth_year>",
        "death": "<death_year>",
        "img": "<image_path>",
        "category":
        {
          "id": "<category_id>",
          "name": "<category_name>"
        },
        "country":
        {
          "id": "<country_id>",
          "name": "<country_name>"
        }, 
        "continent":
        {
          "id": "<continent_id>",
          "name": "<continent_name>"
        }
      },
      {
        ...
      }
    ],
    "entities":
    {
      "<card_id_1>":
      [
        {
          "entity_id": "<card_entity_id>",
          "is_shared": true/false,
          "share_code": "<share_code> or null",
          "is_gold": true/false  
        },
        {
          ...
        }
      ],
      "<card_id_2>":
      [
        ...
      ],
      ...
    }
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

### Liste des entités possédées d'une carte en particulier

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/entities/{card_id}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de récupérer la liste des entités de cartes possédées par l'utilisateur.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Identifiant de carte valide
* Carte possédée par l'utilisateur (min. 1 exemplaire)
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "entities":
    [
      {
        "entity_id": "<card_entity_id>",
        "is_shared": true/false,
        "share_code": "<share_code> or null",
        "is_gold": true/false  
      },
      {
        ...
      }
    ]
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "Card is not owned by user"
}
```

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid card ID"
}
```
</td>
</tr>
</table>

### Liste des catégories

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/categories`
</th>
</tr>
<tr>
<td>Description</td>
<td>Récupère la liste de toutes les catégories de cartes existantes.</td>
</tr>
<tr>
<td>Conditions</td>
<td>Token existant et valide</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "categories":
    [
      {
        "id": "<category_id>",
        "name": "<category_name>",
        "owned_qty": "<qty of cards owned of this category>",
        "total_qty": "<qty of cards in total in this category>",
        "completion_percent": "<percentage of completion of this category>"
      },
      ...
    ]
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

### <span dir="">Liste des </span>pays

<table>
<tr>
<th>

<div>

<span dir="">GET</span> :closed_lock_with_key:

</div></th>
<th>

<div>

`/countries`

</div></th>
</tr>
<tr>
<td>

<div>

<span dir="">Description</span>

</div></td>
<td>

<div>

<span dir="">Récupère la liste de tous les pays de cartes existantes.</span>

</div></td>
</tr>
<tr>
<td>

<div>

<span dir="">Conditions</span>

</div></td>
<td>

<div>

<span dir="">Token existant et valide</span>

</div></td>
</tr>
<tr>
<td>

<div>

<span dir="">Paramètres</span>

</div></td>
<td>Aucun.</td>
</tr>
<tr>
<td>

<div>

<span dir="">Réussite</span>

</div></td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "countries":
    [
      {
        "id": "<country_id>",
        "name": "<country_name>",
        "owned_qty": "<qty of cards owned of this country>",
        "total_qty": "<qty of cards in total in this country>",
        "completion_percent": "<percentage of completion of this country>"
        "continent":
        {
          "id": "<continent_id>",
          "name": "<continent_name>"
        },
      },
      ...
    ]
  }
}
```
</td>
</tr>
<tr>
<td>

<div>

<span dir="">Echec</span>

</div></td>
<td>

<div>

<span dir="">N/A</span>

</div></td>
</tr>
</table>

### <span dir="">Liste des </span>continents

<table>
<tr>
<th>

<div>

<span dir="">GET</span> :closed_lock_with_key:

</div></th>
<th>

`/continents`
</th>
</tr>
<tr>
<td>

<div>

<span dir="">Description</span>

</div></td>
<td>

<div>

<span dir="">Récupère la liste de tousles continents de cartes existantes.</span>

</div></td>
</tr>
<tr>
<td>

<div>

<span dir="">Conditions</span>

</div></td>
<td>

<div>

<span dir="">Token existant et valide</span>

</div></td>
</tr>
<tr>
<td>

<div>

<span dir="">Paramètres</span>

</div></td>
<td>Aucun.</td>
</tr>
<tr>
<td>

<div>

<span dir="">Réussite</span>

</div></td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "continents":
    [
      {
        "id": "<continent_id>",
        "name": "<continent_name>",
        "owned_qty": "<qty of cards owned of this continent>",
        "total_qty": "<qty of cards in total in this continent>",
        "completion_percent": "<percentage of completion of this continent>"
      },
      ...
    ]
  }
}
```
</td>
</tr>
<tr>
<td>

<div>

<span dir="">Echec</span>

</div></td>
<td>

<div>

<span dir="">N/A</span>

</div></td>
</tr>
</table>

### Liste des cartes possédées dans une catégorie en particulier

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/collection/filter/category/{category_id}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet d'obtenir la liste des cartes possédées dans une catégorie en particulier</td>
</tr>
<tr>
<td>Conditions</td>
<td>Token existant et valide</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

voir `/collection`
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid category ID"
}
```
</td>
</tr>
</table>

### Liste des cartes possédées dans un pays en particulier

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/collection/filter/country/{country_id}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet d'obtenir la liste des cartes possédées dans un pays en particulier</td>
</tr>
<tr>
<td>Conditions</td>
<td>Token existant et valide</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

<span dir="">voir `/collection`</span>
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid country ID"
}
```
</td>
</tr>
</table>

### Liste des cartes possédées dans un continent en particulier

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/collection/filter/continent/{continent_id}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet d'obtenir la liste des cartes possédées dans un continent en particulier</td>
</tr>
<tr>
<td>Conditions</td>
<td>Token existant et valide</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

<span dir="">voir `/collection`</span>
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid continent ID"
}
```
</td>
</tr>
</table>

## Pack de récompense

### Vérification du statut du pack

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/reward/status`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de vérifier le statut du pack de récompense.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "is_available": true/false,
    "next_opening": "<next opening timestamp>"
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>N/A</td>
</tr>
</table>

### Ouverture du pack

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/reward/open`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet d'ouvrir le pack de récompenses</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Compte activé
* Pack disponible à l'ouverture
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "cards": 
    [
      {
        "id": "<card_id>",
        "name": "<figure_name>",
        "description": "<card_description>",
        "code": "<card_code>",
        "birth": "<birth_year>",
        "death": "<death_year>",
        "img": "<image_path>",
        "is_new": true/false,
        "is_gold": true/false,
        "category":
        {
          "id": "<category_id>",
          "name": "<category_name>"
        },
        "country":
        {
          "id": "<country_id>",
          "name": "<country_name>"
        }
      },
      {
        ...
      }
    ]
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "
    * Pack is not available yet
    * Account has not been activated yet. Please confirm your e-mail address. "
}
```
</td>
</tr>
</table>

## Partage des cartes

### Récupération du statut de partage d'une carte

<table>
<tr>
<th>

GET :closed_lock_with_key:
</th>
<th>

`/card/share/status/{card_id}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Récupère le statut de partage d'une carte</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Identifiant de carte valide
* Carte possédée
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "success",
  "content":
  {
    "is_more_shareable": true/false,
    "is_more_shareable_gold": true/false,
    "entities":
    [
      {
        "id": "<card entity id>",
        "is_shared": true/false,
        "code": "<share_code> or null"
      },
      {
        ...
      }
    ]
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid card ID"
}
```

```plaintext
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "You do not possess this card"
}
```
</td>
</tr>
</table>

L'attribut `is_more_shareable` décrit si au moins une carte peut encore activer le partage, en plus de ceux qui sont déjà en cours de partage. En l'occurrence, l'attribut est à `true` si au moins deux entités n'ont pas le partage activé.

### Activation du partage d'une carte

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`card/share/enable/{entity_id}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Active le partage d'une entité d'une carte</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Compte activé
* Identifiant d'entité valide
* Entité possédée
* Carte encore partageable
* Entité pas encore partagée
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "card share enabled",
  "content":
  {
    "code": "<card share code>"
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid entity ID"
}
```

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "
    * Card is not shareable
    * Card is already shared 
    * Account has not been activated yet. Please confirm your e-mail address "
}
```
</td>
</tr>
</table>

### Désactivation du partage d'une carte

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`card/share/disable/{entity_id}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Active le partage d'une entité d'une carte</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Compte activé
* Identifiant d'entité valide
* Entité possédée
* Partage activé
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "card share disabled"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "
    * Card is not shared
    * Account has not been activated yet. Please confirm your e-mail address" 
}
```

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid entity ID"
}
```
</td>
</tr>
</table>

### Utilisation d'un code de partage

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/card/activate/{share_code}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet l'utilisation d'un code de partage pour initier le transfert d'une carte</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Compte activé
* Code de partage valide
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "card activated successfully",
  "content":
  {
    "id": "<card_id>",
    "quantity": {card_quantity},
    "is_gold": true/false,
    "name": "<figure_name>",
    "description": "<card_description>",
    "code": "<card_code>",
    "birth": "<birth_year>",
    "death": "<death_year>",
    "img": "<image_path>",
    "category":
    {
      "id": "<category_id>",
      "name": "<category_name>"
    },
    "country":
    {
      "id": "<country_id>",
      "name": "<country_name>"
    }, 
    "continent":
    {
      "id": "<continent_id>",
      "name": "<continent_name>"
    }
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid share code"
}
```

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "Account has not been activated yet. Please confirm your e-mail address"
}
```
</td>
</tr>
</table>

## Administration

Ces fonctions permettent d'effectuer l'administration de l'application et est uniquement destinée aux administrateurs (\`user.is_admin = true\`).

### Créer une carte

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/admin/cards/create`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de créer une nouvelle carte.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Posséder le rôle `admin`
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>

```json
{
  "name": "<card name>",
  "description": "<card_description>",
  "rarity": "<card_rarity>(float)",
  "code": "<card_code>(int)",
  "birth": "",
  "death": "",
  "img": "<img_path>",
  "country": "<country name>",
  "continent": "<continent_name>",
  "category": "<category_name>"
}
```
</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "card created successfully",
  "content":
  {
    "id": "<new card id>"
  }
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "
    * Card with the same name already exists" 
}
```
</td>
</tr>
</table>

### Supprimer une carte

<table>
<tr>
<th>

POST :closed_lock_with_key:
</th>
<th>

`/admin/cards/delete/{card_id}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Permet de définitivement supprimer une carte.</td>
</tr>
<tr>
<td>Conditions</td>
<td>

* Token existant et valide
* Posséder le rôle `admin`
* Aucune entité de carte fait référence à cette carte
</td>
</tr>
<tr>
<td>Paramètres</td>
<td>Aucun.</td>
</tr>
<tr>
<td>Réussite</td>
<td>

```json
{
  "success": true,
  "status": 200,
  "error": null,
  "message": "card deleted successfully"
}
```
</td>
</tr>
<tr>
<td>Echec</td>
<td>

```json
{
  "success": false,
  "status": 403,
  "error": "FORBIDDEN",
  "message": "There is still cards entities that reference this card" 
}
```

```plaintext
{
  "success": false,
  "status": 404,
  "error": "NOT FOUND",
  "message": "Invalid card ID" 
}
```
</td>
</tr>
</table>

## Classement des joueurs

TODO