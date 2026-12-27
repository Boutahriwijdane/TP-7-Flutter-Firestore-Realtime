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
## Vérification des règles de sécurité (H.5)

Les tests ont été réalisés à l'aide du simulateur de règles Firebase
afin de vérifier les autorisations de lecture avec et sans authentification.

### Cloud Firestore

| Sans authentification | Avec authentification |
|:---:|:---:|
| ![Lecture refusée](screenshots/security/firestore_read_denied.png) | ![Lecture autorisée](screenshots/security/firestore_read_allowed.png) |
| 🔴 Lecture refusée | 🟢 Lecture autorisée |

La lecture du document `/users/test` est refusée lorsque
`request.auth` est nul et autorisée lorsque l'utilisateur est authentifié.

### Realtime Database

| Sans authentification | Avec authentification |
|:---:|:---:|
| ![Lecture refusée](screenshots/security/realtime_read_denied.png) | ![Lecture autorisée](screenshots/security/realtime_read_allowed.png) |
| 🔴 Lecture refusée | 🟢 Lecture autorisée |

La lecture du nœud `/users` est conditionnée par la règle
`auth != null`.

### Validation d'une adresse email invalide

Un test temporaire a été réalisé directement dans le code Flutter
afin de contourner la validation du formulaire et de vérifier
les règles de sécurité côté serveur.

Les données envoyées étaient les suivantes.

- Nom : Test Invalide
- Email : email-invalide

![Refus des écritures invalides](screenshots/security/invalid_email_denied.png)

Les deux bases de données ont refusé l'écriture avec une erreur
`permission-denied`, malgré l'authentification de l'utilisateur.

Le code temporaire a ensuite été retiré.

### Synthèse des tests

| Test | Firestore | Realtime Database |
|---|---|---|
| Lecture sans authentification | ❌ Refusée | ❌ Refusée |
| Lecture avec authentification | ✅ Autorisée | ✅ Autorisée |
| Écriture avec un email valide | ✅ Autorisée | ✅ Autorisée |
| Écriture avec un email invalide | ❌ Refusée | ❌ Refusée |

Tous les résultats obtenus correspondent aux comportements attendus.
