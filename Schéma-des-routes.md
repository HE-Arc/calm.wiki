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
| Paramètres vue | Aucun. |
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
| Conditions           | - Être connecté<br>- E-mail pas encore vérifié               |
| Actions possibles    | - Entrée du code de confirmation, puis validation => `PUT /email/confirm` <br>- Renvoi du code de confirmation par e-mail => `POST /email/confirm` |
| Paramètres vue       | Aucun.                                                       |
| Redirection si échec | - `GET /login` si pas connecté <br>- `GET /` si e-mail déjà vérifié |

### Renvoi du code de confirmation

| POST                    | `/email/confirm`                                             |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Renvoi du code de confirmation par e-mail                    |
| Conditions              | - Être connecté<br>- E-mail pas encore vérifié<br>- Dernier e-mail envoyé il y a plus de 2 minutes |
| Paramètres              | Aucun                                                        |
| Redirection si réussite | `GET /email/confirm`                                         |
| Redirection si échec    | - `GET /login` si pas connecté<br>- `GET /` si e-mail déjà vérifié<br>- `GET /email/confirm` si e-mail envoyé il y a moins de 2 minutes |

### Confirmation de l'adresse e-mail (validation)

| PUT                     | `/email/confirm`                                             |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Validation du formulaire de validation de l'adresse e-mail   |
| Conditions              | - Être connecté<br>- E-mail pas encore vérifié<br>- Code valide |
| Paramètres              | - `code` : code de confirmation                              |
| Redirection si réussite | `GET /` + message                                            |
| Redirection si échec    | - `GET /login` si pas connecté<br>- `GET /` si e-mail déjà vérifié<br>- `GET /email/confirm` si code invalide |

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
| Paramètres vue       | - `name` : nom de l'utilisateur<br>- `email` : adresse e-mail de l'utilisateur<br>- `is_verified` : booléen déterminant si l'adresse e-mail a été vérifiée<br>- `is_admin` : booléen déterminant si l'utilisateur est un administrateur |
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

## Gestion des réservations

### Affichage des réservations

| GET                  | `/reservations`                                              |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage des réservations de l'utilisateur.                 |
| Conditions           | Être connecté                                                |
| Paramètres vue       | voir ci-dessous                                              |
| Actions possibles    | - Afficher les détails d'une réservation => `GET /reservations/{id}`<br>- Supprimer une réservation => `DELETE /reservations/{id}`<br>- Créer une nouvelle réservation => `GET /reservations/create` |
| Redirection si échec | `GET /login` si pas connecté                                 |

#### Paramètres vue

```php
[
  "reservations" =>
  [
    [
      "id" => "<id>",
      "date" => "YYY-MM-DD",
      "start" => "HH:MM",
      "stop" => "HH:MM",
      "duration" => "<duration minutes>",
      "organisation" => "<organisation name>",
      "laundry" => "<laundry name>",
      "machine" => "<machine name>",
      "type" => 
      [
        "id" => "WASH/DRY",
        "name" => "Lavage/Séchage"
      ],
    ],
    [
      <another reservation>...
    ]
  ]
]
```

### Affichage des détails d'une réservation

| GET                  | `/reservations/{id}`                                         |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage des détails d'une réservation                      |
| Conditions           | - Être connecté<br>- Identifiant valide<br>- Réservation appartient à l'utilisateur |
| Paramètres vue       | voir ci-dessous                                              |
| Actions possibles    | - Supprimer la réservation => `DELETE /reservations/{id}`<br>- Signaler un problème sur la machine => `GET /reports/create` |
| Redirection si échec | - `GET /login` si pas connecté<br>- `404 not found` dans les autres cas |

#### Paramètres vue

```php
[
  "id" => "<reservation ID>",
  "start" => "<timestamp>",
  "stop" => "<timestamp>",
  "machine" => 
  [
    "id" => "<machine id>",
    "name" => "<machine name>"
  ],
  "laundry" => 
  [
    "id" => "<laundry id>",
    "name" => "<laundry name>"
  ],
  "organisation" => 
  [
    "id" => "<organisation id>",
    "name" => "<organisation name>"
  ]
]
```

### Suppression d'une réservation

| DELETE                  | `/reservations/{id}`                                         |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Suppression d'une réservation.                               |
| Conditions              | - Être connecté<br>- Identifiant valide<br>- Réservation appartenant à l'utilisateur<br>- Réservation ne se situant pas dans le passé |
| Paramètres              | Aucun.                                                       |
| Redirection si réussite | `GET /reservations`                                          |
| Redirection si échec    | - `GET /login` si pas connecté<br>- `GET /reservations/{id}` si réservation se situe dans le passé<br>- `GET /reservations` dans les autres cas. |

### Recherche d'une disponibilité (vue)

| GET                  | `/reservations/create`                                       |
| -------------------- | ------------------------------------------------------------ |
| Description          | Affichage du formulaire permettant de rechercher une disponibilité |
| Conditions           | - Être connecté<br>- Adresse e-mail vérifiée                 |
| Paramètres vue       | voir ci-dessous.                                             |
| Actions possibles    | Sélection de :<br>- organisation<br>- buanderie<br>- type de machine<br>- Jour de lessive<br>- Durée de la réservation<br>Puis validation => `POST /reservations/create` |
| Redirection si échec | - `GET /login` si pas connecté<br>- `GET /email/confirm` si e-mail pas vérifié |

#### Paramètres vue

```php
[
  "organisations" => // organisations the user belongs to
  [
    [
      "id" => "<id>",
      "name" => "<name>",
      "laundries" => 
      [
        [
          "id" => "<id>",
          "name" => "<name>",
          "description" => "<description>"
        ],
        [
          <another laundry>...
        ],
      ]
    ],
    [
    	<another organisation> ...
  	],
  ],
  
  "types" => // types of machines
  [
    [
      "id" => "WASH",
      "name" => "Lavage"
    ],
    [
      "id" => "DRY",
      "name" => "Séchage"
    ]
  ]
]
```

### Création d'une réservation (vue)

| POST                 | `/reservations/create`                                       |
| -------------------- | ------------------------------------------------------------ |
| Description          | Validation des choix puis affichage des disponibilité selon ces choix. |
| Conditions           | - Être connecté<br>- E-mail vérifié<br>- Paramètres valides (identifiants existants, date formatée correctement, ...) |
| Paramètres à fournir | - `laundry` : identifiant de la buanderie <br>- `type` : type de machine<br>- `day` : jour de la lessive, formaté `YYYY-MM-DD` <br>- `duration` : durée de la lessive, en minutes (nombre entier). |
| Paramètres vue reçus | voir ci-dessous                                              |
| Actions possibles    | - Choix d'une des réservations proposées, puis validation => `POST /reservations` |
| Redirection si échec | - `GET /login` si pas connecté<br>- `GET /email/confirm` si e-mail pas vérifié<br>- `GET /reservations`  si paramètres invalides |

#### Paramètres vue

```php
[
  "organisation" => "organisation name"
  "laundry" => "<laundry name>",
  "date" => "YYYY-MM-DD",
  
  "type" => [
    "id" => "WASH/DRY",
    "name" => "Lavage/Séchage"
  ],
  
  "reservations" => 
  [
    [
      "id" => "<id>",
      "machine" => "<machine name>",
      "description" => "<machine description>",
      "start" => "<timestamp>",
      "end" => "<timestamp>",
    ],
    [
      <another reservation proposition>...
    ],
  ]
]
```

### Création d'une réservation (validation)

| POST                    | `/reservations`                                              |
| ----------------------- | ------------------------------------------------------------ |
| Description             | Validation du choix d'une réservation.                       |
| Conditions              | - Être connecté<br>- Identifiant de réservation valide       |
| Paramètres              | `id` : identifiant d'une réservation reçue avec `POST /reservations` |
| Redirection si réussite | `GET /reservations/{id}` (cet identifiant n'est pas le même que celui reçu en paramètre) |
| Redirection si échec    | - `GET /login` si pas connecté<br>- `GET /reservations/create` si identifiant invalide |

