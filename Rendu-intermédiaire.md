# Déploiement de l'application et connexion à CALM
L'application est actuellement déployée sur le container à l'adresse suivante : [CALM](https://calm.k8s.ing.he-arc.ch).

Pour tester le fonctionnement de l'application, vous pouvez vous connecter à un utilisateur de test, depuis le formulaire de connexion, avec les identifiants suivants:

**Nom d'utilisateur**
```bash
test@example.com
```

**Mot de passe**
```bash
password
```

# Page d'affichage de BDD
L'affichage d'une liste de données provenant de la base de données, dans notre application, correspond à la liste des réservations de l'utilisateur. Pour y avoir accès, après s'est connecté, il faut se rendre sous "Réservations".

Normalement, la liste des réservations de l'utilisateur s'affiche. On peut voir le détail de chacune en cliquant dessus et la supprimer.

# Page d'enregistrement BDD
Pour l'enregistrement de nouvelles entrées dans la base de données, dans notre application, correspond l'ajout d'une nouvelle réservation.
Pour ce faire, toujours en étant connecté, il faut se rendre sous "Réservations" et cliquer sur le bouton "Ajouter une nouvelle réservation".
Ensuite, il faut compléter le formulaire pour rechercher une disponibilité. Puis, l'utilisateur doit choisir parmi la liste des disponibilités laquelle il veut réserver et cliquer sur le bouton "Réserver". 

Normalement, le détail de la réservation apparaît et en cliquant sur la croix en haut à droite, on voit apparaître la nouvelle réservation en haut de la liste (si elle est plus récente que les réservations précédentes).

# Respect des conventions et des bonnes pratiques / Respect du pattern MVC
[Code source de l'application](https://github.com/HE-Arc/calm)

# Déploiement de l'application en local
Pour récupérer le projet en local, vous pouvez suivre la documentation suivante : [Démarrer le projet](https://github.com/HE-Arc/calm/wiki/D%C3%A9marrer-le-projet)