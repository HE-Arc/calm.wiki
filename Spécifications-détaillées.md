# Objectifs primaires

> Ces objectifs sont primordiaux et doivent être intégrés tout au long du processus de développement du projet.

## Gestion utilisateurs

L'application doit permettre l'authentification des utilisateurs avec différents rôles, incluant les locataires et les administrateurs (gestionnaires d'immeubles).

* Les locataires peuvent s'inscrire, se connecter, ainsi que modifier et supprimer leur profil.
* Les administrateurs peuvent ajouter des locataires aux organisations.

## Gestion des réservations

Les locataires ont la capacité de réserver une machine à laver pour une plage horaire spécifique. Ces réservations doivent être limitées en fonction de la disponibilité des machines et des horaires.

## Portail administrateur pour les administrateurs

### Gestion des organisations

Les administrateurs peuvent créer, visualiser et supprimer des organisations.

### Gestion des Buanderies

* Chaque organisation doit avoir au moins une buanderie.
* Les gestionnaires d'immeubles peuvent ajouter, modifier et supprimer des buanderies.
* Chaque buanderie doit avoir une liste de machines disponibles, comprenant des machines à laver et des sèche-linge.

***

# Objectifs secondaires

> Les fonctionnalités suivantes seront progressivement intégrées dans le projet. Tous les objectifs ne seront pas nécessairement mis en œuvre, cela dépendra du temps dont nous disposons.

## Génération d'un QR code / lien pour rejoindre une organisation

Les administrateurs ont la possibilité créer un lien d'invitation sous forme de QR code, permettant aux locataires de rejoindre une organisation. Les locataires qui utilisent ce lien sont automatiquement ajoutés à l'organisation.

## Ajout de contraintes

Il est possible de restreindre le nombre de réservations effectuées par un locataire pendant une certaine période. Par exemple, un locataire peut être autorisé à effectuer uniquement trois réservations par semaine pour l'utilisation des machines à laver.

## Affichage de l'état de la machine

Les machines peuvent être dans l'un des états suivants : Fonctionnel ou Hors service.

* Les administrateurs peuvent visualiser l'état des machines par buanderie.
* Les locataires ont la possibilité de signaler dans le système si une machine n'est pas fonctionnelle. Si une machine est hors service, les locataires ne peuvent pas la réserver

## Envoi de demande de changement d'une réservation existante à l'autre locataire

Les locataires ont la possibilité d'envoyer des demandes formelles de modification de réservation à d'autres locataires. Une fois que le locataire concerné accepte la demande, le système propose de modifier sa réservation et notifie le demandeur de l'état de sa demande.

## Réservations récurrentes

Les utilisateurs peuvent planifier des réservations récurrentes, telles que des plages horaires hebdomadaires ou mensuelles.

***

# Objectifs tertiaires

> Les objectifs tertiaires sont totalement facultatifs et ne seront pas intégrés lors de la phase initiale du développement de l'application. Ils servent de base pour d'éventuelles évolutions futures du projet.

## Gestion de la monétique

Le système intègrera un système de paiement en ligne sécurisé pour les réservations, avec un historique des transactions accessible aux administrateurs.

