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
  "token": "<api token>",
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

## Inscription et authentification

### Connexion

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
<th>POST</th>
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
<td>

```json
{
  "token": "<valid api token>"
}
```
</td>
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
<td>

```json
{
  "success": false,
  "status": 401,
  "error": "UNAUTHORIZED",
  "message": "Invalid token"
}
```
</td>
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
  "status": 400,
  "error": "BAD REQUEST",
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
<td>Vérifie si le nom d'utilisateur spécifié est déjà utilisé par un autre compte. Utile au moment de l'inscription.</td>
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
  "message": "The username {username} is/isn't available.",
  "content":
  {
    "is_available": true/false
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
<td>Vérifie si l'adresse e-mail spécifiée est déjà utilisée par un autre compte. Utile au moment de l'inscription.</td>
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
  "message": "The e-mail {email} is/isn't available.",
  "content":
  {
    "is_available": true/false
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

`/account/verify/{verification_code}`
</th>
</tr>
<tr>
<td>Description</td>
<td>Déclenche la vérification du compte pour confirmer l'adresse e-mail.</td>
</tr>
<tr>
<td>Conditions</td>
<td>Le compte doit ne pas avoir été vérifié. </td>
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
  "status": 400,
  "error": "BAD REQUEST",
  "message": "
    * Account already verified
    * Invalid verification code"
}
```
</td>
</tr>
</table>

