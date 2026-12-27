# Atelier 7 · Gestion des utilisateurs avec Flutter et Firebase

L’application propose deux onglets pour ajouter, consulter, modifier et supprimer des fiches. Chaque onglet écoute sa propre base. Une modification saisie dans la console Firebase apparaît dans la liste correspondante sans recharger Chrome.


| Cloud Firestore | Realtime Database |
|---|---|
| ![Trois profils dans Firestore](screenshots/02-firestore.webp) | ![Trois profils dans Realtime Database](screenshots/03-realtime.webp) |

## Architecture

- `lib/main.dart` initialise Firebase, ouvre une session anonyme si nécessaire et conserve les deux pages avec IndexedStack.
- `lib/pages/home_page.dart` et `lib/pages/realtime_page.dart` affichent les formulaires et les listes avec StreamBuilder.
- `lib/widgets/user_dialog.dart` regroupe les validateurs et le formulaire de modification.
- `lib/services/` contient les services Firestore et Realtime Database.

| Opération | Firestore | Realtime Database |
|---|---|---|
| Création | doc(id).set | push puis set |
| Écoute | orderBy et snapshots | onValue |
| Modification | update | update |
| Suppression | delete | remove |
| Date serveur | FieldValue.serverTimestamp | ServerValue.timestamp |

## Exécution sur Chrome

1. Installer Flutter, Firebase CLI et FlutterFire CLI. Ouvrir le dossier contenant pubspec.yaml.
2. Dans un projet Firebase dédié, créer Firestore et Realtime Database, puis activer le fournisseur Anonyme dans Authentication.
3. Publier les [règles Firestore](rules/firestore.rules) et les [règles Realtime Database](rules/database.rules.json) dans les consoles correspondantes. Les sessions anonymes partagent les mêmes droits sur les fiches. Utiliser uniquement des données fictives.
4. Sélectionner le projet voulu avec FlutterFire et vérifier la présence de databaseURL dans lib/firebase_options.dart.

```powershell
flutter pub get
firebase login
flutterfire configure --platforms=android,web
flutter analyze lib
flutter run -d chrome
```

## Recherche par préfixe

La comparaison distingue les majuscules des minuscules. Effacer le texte pour revenir à la liste complète.

| Sa | sa | xyz |
|---|---|---|
| ![Sa retrouve Sara El Alaoui](screenshots/11-recherche.webp) | ![sa ne retourne aucun profil](screenshots/12-casse.webp) | ![xyz ne retourne aucun profil](screenshots/13-vide.webp) |

## Accès et configuration

Avant la connexion, Firestore renvoie permission-denied. Après connexion anonyme, le profil de Sara est accessible.

<details>
<summary>Voir les captures</summary>

**Lecture refusée avant la connexion**

![Lecture refusée avant la connexion](screenshots/01-refus.webp)

**Compte anonyme**

![Compte anonyme](screenshots/08-anonyme.webp)

**Règles Cloud Firestore**

![Règles Cloud Firestore](screenshots/06-regles-firestore.webp)

**Règles Realtime Database**

![Règles Realtime Database](screenshots/07-regles-realtime.webp)

**Configuration Android et Web**

![Configuration Android et Web](screenshots/18-flutterfire.webp)

</details>

## Stockage et modification

La valeur createdAt du profil d’Adam reste égale à 1798327435229 après la modification du nom.

<details>
<summary>Voir les captures</summary>

**Collection users et document de Lina**

![Collection users et document de Lina](screenshots/04-documents.webp)

**Arbre JSON et clés générées**

![Arbre JSON et clés générées](screenshots/05-noeuds.webp)

**Modification du nom d’Adam**

![Modification du nom d’Adam](screenshots/14-edition-adam.webp)

**Date de création conservée**

![Date de création conservée](screenshots/15-maj-adam.webp)

</details>

## Confirmation avant suppression

Le choix Annuler ferme le dialogue. Seule la confirmation déclenche la suppression.

<details>
<summary>Voir les captures</summary>

**Confirmation dans Firestore**

![Confirmation dans Firestore](screenshots/09-confirmation-firestore.webp)

**Confirmation dans Realtime Database**

![Confirmation dans Realtime Database](screenshots/10-confirmation-realtime.webp)

</details>

## Synchronisation en temps réel

Le changement de nom de Sara a été effectué séparément dans chaque console. Les deux listes se mettent à jour sans actualisation manuelle.

<details>
<summary>Voir les captures</summary>

**Sara El Alaoui dans Firestore**

![Sara El Alaoui dans Firestore](screenshots/17-synchro-firestore.webp)

**Sara El Alaoui dans Realtime Database**

![Sara El Alaoui dans Realtime Database](screenshots/16-synchro-realtime.webp)

</details>

## Questions de réflexion

### 1. Quelle différence observe-t-on entre la représentation des données dans les deux consoles ?

Cloud Firestore organise les données sous forme de collections contenant des documents. Chaque document possède un identifiant unique et des champs typés.

Realtime Database organise les données sous forme d’un arbre JSON composé de nœuds et de sous-nœuds.

Dans notre application, un utilisateur est représenté par un document dans la collection `users` de Firestore, tandis que dans Realtime Database, il est représenté par un nœud accessible à travers un chemin comme `/users/demo1`.

### 2. Pourquoi utiliser update() pour modifier un utilisateur plutôt que set() ?

La méthode `update()` permet de modifier uniquement les champs spécifiés tout en conservant les autres informations existantes.

La méthode `set()`, utilisée sans option de fusion, remplace les données présentes à l’emplacement ciblé.

Lors de nos tests, la modification du nom « Adam Benali » en « Adam El Benali » a conservé la valeur initiale du champ `createdAt`. Cela permet d’éviter la perte involontaire de données.

### 3. Pourquoi valider les données dans les règles de sécurité alors que le formulaire Flutter contient déjà une validation ?

La validation côté Flutter améliore l’expérience utilisateur et permet de détecter les erreurs de saisie.

Cependant, un utilisateur peut envoyer directement des données à Firebase sans passer par le formulaire de l’application.

Les règles de sécurité permettent donc de contrôler les autorisations et la validité des données côté serveur, indépendamment de l’interface utilisée.

Cette double validation contribue à garantir la sécurité et la cohérence des données.

### 4. Quelle base de données choisir pour une application de chat ou un catalogue de produits ?

- **Application de chat :** Realtime Database est particulièrement adaptée à la gestion de la présence en ligne grâce aux mécanismes `.info/connected` et `onDisconnect()`.
- **Catalogue de produits :** Cloud Firestore est plus adapté grâce à ses fonctionnalités de filtrage, de tri, d’indexation et de requêtes combinées.

Le choix dépend de la structure des données et des besoins fonctionnels de l’application.

### 5. Que se passe-t-il lorsque les règles du mode test expirent ?

Lorsque la date d’expiration définie dans les règles du mode test est dépassée, les opérations de lecture et d’écriture qui dépendent de cette autorisation sont refusées.

L’application peut alors afficher une erreur `permission-denied`. Les données restent néanmoins enregistrées dans la base.

Dans notre projet, nous avons remplacé les règles temporaires par des règles reposant sur l’authentification anonyme et la validation des données.
