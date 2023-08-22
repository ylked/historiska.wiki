Exemple :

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
  "result1": "...",
  ...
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
  "message": "...",
  ...
}
```
</td>
</tr>
</table>

---

<table>
<tr>
<th>POST</th>
<th>

`/login`
</th>
</tr>
<tr>
<td>Description</td>
<td>Connexion à l'application et récupération du token d'authentification.</td>
</tr>
<tr>
<td>Conditions</td>
<td>Être déconnecté (token inexistant ou expiré)</td>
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
<td>Réussite 200</td>
<td>

```json
{
  "success": true,
  "token": "<new api token>",
  "expires_at": "<expiration timestamp>"
}
```
</td>
</tr>
<tr>
<td>Echec 401</td>
<td>

```json
{
  "success": false,
  "message": "incorrect login informations"
}
```
</td>
</tr>
<tr>
<td>Echec 405</td>
<td>

```json
{
  "success": false,
  "message": "Account already logged in. Please logout first"
}
```
</td>
</tr>
</table>

