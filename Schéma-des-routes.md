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
## Messages

Dans toutes les vues, un paramètre `message` est transmis. Il permet d'afficher une *notification* unique à l'utilisateur. La structure de la variable est la suivante : 

```php
message = [
  "severity" => "debug/info/success/warning/error",
  "content" => "<message content>"
];
```

Le champ `severity` permet de spécifier la *sévérité* du message. Cela permet une mise en forme correspondante. 

## Page d’accueil

| GET                  | `/`                                                          |
| -------------------- | ------------------------------------------------------------ |
| Description          | Page d’accueil du site. Affichage de la description de l’application. |
| Conditions           | Aucune.                                                      |
| Actions possibles    | - Connexion => `GET /login`  **uniquement si non connecté**<br> - Inscription => `GET /register`**uniquement si non connecté**<br> - Accéder à l'app => `GET /` **uniquement si connecté** |
| Paramètres vues      | Aucun.                                                       |
| Redirection si échec | N/A                                                          |
## Connexion et inscription
### Connexion (vue)
| GET         | `/login`                          |
|-------------|-----------------------------------|
| Description | Affichage de la page de connexion |
| Conditions | Utilisateur pas connecté|
| Actions possibles| - Connexion (champ adresse e-mail et mot de passe) puis **validation** => `POST /login` <br> - Inscription (lien) => `GET /register` |
|Paramètres vue | Aucun. |
| Redirection si échec | `GET /`|
### Connexion (validation)
|POST|`/login`|
|---|---|
|Description|Validation du formulaire de connexion|
|Conditions|- Ne pas être connecté<br>- identifiants corrects|
|Paramètres| - `email` : l'adresse e-mail <br> - `password` le mot de passe|
|Redirection si réussite|`GET /`|
|Redirection si échec| - `GET /login` si mot de passe incorrect<br>- `GET /` si utilisateur déjà connecté|
### Inscription (vue)
| GET | `/register` |
|---|---|
|Description| Affichage de la page d'inscription|
| Conditions | Ne pas être connecté |
| Actions possibles | - Remplir formulaire puis valider => `POST /register`<br>- Connexion (lien) => `GET /login` |
| Paramètres vue | `message => ['severity' => '', 'content' => '']` : éventuel message à afficher à l'utilisateur (par exemple : adresse e-mail déjà utilisée). Le champ `severity` contient une chaîne de caractères pouvant valoir `success`, `info`, `warning` ou `error`. Le champ `content` contient le corps du message.|
| Redirection si échec | `GET /` |
### Inscription (validation)
| POST | `/register` |
|-|-|
| Description | Validation du formulaire d'inscription |
| Conditions | Ne pas être connecté |
| Paramètres | - `email`<br>- `name`<br>- `password`<br>- `password_repeat`<br>- `is_admin` (optional) : création d'un compte d'administrateur ou non <br>- `code` (optional) : code d'invitation pour rejoindre une organisation|
| Redirection si réussite | `GET /` |
| Redirection si échec | - `GET /` si déjà connecté<br>- `GET /register` si erreur dans le formulaire|

### Confirmation de l'adresse e-mail (vue)

| GET                  | `/email/confirm`                                             |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage de la page pour entrer le code reçu par e-mail pour activer le compte |
| Conditions           | - Être connecté<br>- E-mail par encore vérifié               |
| Actions possibles    | Entrée du code de confirmation, puis validation => `PUT /email/confirm` |
| Paramètres vue       | Aucun.                                                       |
| Redirection si échec | - `GET /login` si pas connecté <br>- `GET /` si e-mail déjà vérifié |

### Confirmation de l'adresse e-mail (validation)

| PUT                     | `/email/confirm`                                             |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Validation du formulaire de validation de l'adresse e-mail   |
| Conditions              | - Être connecté<br>- E-mail pas encore vérifié<br>- Code valide |
| Paramètres              | - `code` : code de confirmation                              |
| Redirection si réussite | `GET /` + message                                            |
| Redirection si échec    | - `GET /login` si pas connecté<br>- `GET /` si e-mail déjà vérifié<br>- `GET /email/confirm` si code invalide + message |

### Confirmation de l'adresse e-mail (lien direct)

| GET                     | `/email/confirm/direct/{unique_code}`                        |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Validation de l'adresse e-mail directement depuis le lien reçu par e-mail. **C'est ce lien qu'il faut envoyer par e-mail**. |
| Conditions              | Code valide                                                  |
| Paramètres              | Aucun                                                        |
| Redirection si réussite | `GET /` + message                                            |
| Redirection si échec    | - `GET /` si code invalide + message                         |

## Gestion du profil 

### Affichage du profil (vue)

| GET                  | `/profile`                                                   |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage des détails du profil.                             |
| Conditions           | - Être connecté                                              |
| Paramètres vue       | - `name` : nom de l'utilisateur<br>- `email` : adresse e-mail de l'utilisateur<br>- `is_verified` : booléen déterminant si oui ou nom l'adresse e-mail est vérifiée |
| Actions possibles    | - Modification du nom => `GET /profile/name`<br>- Modification de l'e-mail => `GET /profile/email`<br>- Modification du mot de passe => `GET /profile/password`<br>- Suppression du compte => `GET /profile/delete` |
| Redirection si échec | `GET /login` si pas connecté                                 |

### Modification du nom (vue)

| GET                  | `/profile/name`                                              |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage du formulaire permettant de modifier le nom.       |
| Conditions           | Être connecté                                                |
| Paramètres vue       | `name` : nom actuel de l'utilisateur                         |
| Actions possibles    | Entrée du nouveau nom puis validation => `PUT /profile/name/update` |
| Redirection si échec | `GET /login` si pas connecté.                                |

### Modification du nom (validation)

| PUT                     | `/profile/name`                                         |
| ----------------------- | ------------------------------------------------------- |
| Description             | Validation du formulaire permettant de modifier le nom. |
| Conditions              | Être connecté                                           |
| Paramètres              | `name` : nouveau nom                                    |
| Redirection si réussite | `GET /profile`                                          |
| Redirection si échec    | `GET /login` si non-connecté                            |

### Modification de l'adresse e-mail (vue)

| GET                  | `/profile/email`                                             |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage du formulaire permettant de modifier l'adresse e-mail |
| Conditions           | Être connecté                                                |
| Paramètres vue       | `email` : adresse e-mail actuelle de l'utilisateur           |
| Actions possibles    | Entrée de la nouvelle adresse puis validation => `PUT /profile/email` |
| Redirection si échec | `GET /login` si pas connecté                                 |

### Modification de l'adresse e-mail (validation)

| PUT                     | `/profile/email`                                             |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Validation du formulaire permettant de modifier l'adresse e-mail |
| Conditions              | - Être connecté<br>- Nouvelle adresse e-mail différente de la précédente<br>- Format de l'adresse e-mail valable (regex+DNS)<br>- Adresse e-mail pas encore utilisée |
| Paramètres              | `email` : nouvelle adresse e-mail                            |
| Redirection si réussite | `GET /profile`                                               |
| Redirection si échec    | - `GET /login` si pas connecté<br>- `GET /profile/email` si adresse e-mail déjà utilisée, si même que l'ancienne ou si format invalide |

### Modification du mot de passe (vue)

| GET                  | `/profile/password`                                          |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage du formulaire permettant de modifier le mot de passe |
| Conditions           | Être connecté                                                |
| Paramètres vue       | Aucun                                                        |
| Actions possibles    | - Entrée du nouveau mot de passe + confirmation, puis validation => `PUT /profile/password` |
| Redirection si échec | `GET /login` si pas connecté                                 |

### Modification du mot de passe (validation)

| PUT                     | `/profile/password`                                          |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Validation du formulaire permettant de modifier le mot de passe. |
| Conditions              | - Être connecté<br>- Mot de passe actuel correct<br>- Deux mots de passes identiques<br>- Nouveau mot de passe différent du précédent<br>- Mot de passe respectant les exigences de sécurité |
| Paramètres              | - `current_password` : mot de passe actuel<br>- `new_password` : le nouveau mot de passe<br>- `repeat_password` : confirmation du nouveau mot de passe |
| Redirection si réussite | `GET /profile`                                               |
| Redirection si échec    | - `GET /login` si pas connecté<br>- `GET /profile/password` dans les autres cas |

### Suppression du compte (vue)

| GET                  | `/profile/delete`                                            |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage du formulaire permettant de supprimer le compte.   |
| Conditions           | - Être connecté                                              |
| Paramètres vue       | Aucun                                                        |
| Actions possibles    | - Entrée du mot de passe puis validation de la suppression => `DELETE /profile` |
| Redirection si échec | `GET /login` si pas connecté                                 |

### Suppression du compte (validation)

| DELETE                  | `/profile`                                                   |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Validation du formulaire permettant la suppression du compte. |
| Conditions              | - Être connecté<br>- Mot de passe valide                     |
| Paramètres              | `password` : mot de passe actuel                             |
| Redirection si réussite | `GET /`                                                      |
| Redirection si échec    | - `GET /login` si pas connecté<br>- `GET /profile/delete` si mot de passe incorrect |

