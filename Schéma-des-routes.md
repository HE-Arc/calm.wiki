## Exemple
### Validation formulaire
| <POST/PUT/DELETE>       | `/endpoint` |
|-------------------------|-------------|
| Description             |             |
| Conditions              |             |
| Paramètres              |             |
| Redirection si réussite |             |
| Redirection si échec    |             |
### Page vue 
| GET                  | `/endpoint`                                                  |
|----------------------|--------------------------------------------------------------|
| Description          | Description de la page                                       |
| Conditions           | Conditions à remplir pour afficher cette page                |
| Actions possibles    | Liste des routes accessibles depuis cette page               |
| Paramètres vues      | Liste associative des paramètres envoyés par le contrôleur à la vue |
| Redirection si échec | Route de redirection si les conditions ne sont pas remplies  |
## Page d’accueil
| GET                  | `/home`                                                      |
|----------------------|--------------------------------------------------------------|
| Description          | Page d’accueil du site. Affichage de la description de l’application.  |
| Conditions           | Aucune.                                                      |
| Actions possibles    | - Connexion => `GET /login`  **uniquement si non connecté**<br> - Inscription => `GET /register`**uniquement si non connecté**<br> - Accéder à l'app => `GET /` **uniquement si connecté**  |
| Paramètres vues      | Aucun.                                                       |
| Redirection si échec | N/A                                                          |
## Authentification
### Connexion (affichage)
| GET         | `/login`                          |
|-------------|-----------------------------------|
| Description | Affichage de la page de connexion |
| Conditions | Utilisateur pas connecté|
| Actions possibles| - Connexion (champ adresse e-mail et mot de passe) puis **validation** => `POST /login/validate` <br> - Inscription (lien) => `GET /register`|
|Paramètres vue | `message => ['severity' => '', 'content' => '']` : éventuel message à afficher à l'utilisateur (par exemple : identifiants incorrects). Le champ `severity` contient une chaîne de caractères pouvant valoir `success`, `info`, `warning` ou `error`. Le champ `content` contient le corps du message. |
| Redirection si échec | `GET /`
### Connexion (validation)
|POST|`/login/validate`|
|---|---|
|Description|Validation du formulaire de connexion|
|Conditions|- Ne pas être connecté<br>- identifiants corrects|
|Paramètres| - `email` : l'adresse e-mail <br> - `password` le mot de passe|
|Redirection si réussite|`GET /home`|
|Redirection si échec| - `GET /login` si mot de passe incorrect<br>- `GET /` si utilisateur déjà connecté|
### Inscription (affichage)
| GET | `/register` |
|---|---|
|Description| Affichage de la page d'inscription|
| Conditions | Ne pas être connecté | 
| Actions possibles | - Remplir formulaire puis valider => `POST /register/vaildate`<br>- Connexion (lien) => `GET /login`|
| Paramètres vue | `message => ['severity' => '', 'content' => '']` : éventuel message à afficher à l'utilisateur (par exemple : adresse e-mail déjà utilisée). Le champ `severity` contient une chaîne de caractères pouvant valoir `success`, `info`, `warning` ou `error`. Le champ `content` contient le corps du message.|
| Redirection si échec | `GET /` |
### Inscription (validation)
| POST | `/register/validate`|
|-|-|
| Description | Validation du formulaire d'inscription | 
| Conditions | Ne pas être connecté | 
| Paramètres | - `email`<br>- `name`<br>- `password`<br>- `password_repeat`<br>- `is_admin` (optional) : création d'un compte d'administrateur ou non <br>- `code` (optional) : code d'invitation pour rejoindre une organisation|
| Redirection si réussite | `GET /` |
| Redirection si échec | - `GET /` si déjà connecté<br>- `GET /register` si erreur dans le formulaire|


