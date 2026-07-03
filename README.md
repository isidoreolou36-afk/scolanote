# ScolaNote Bénin

Application de gestion des notes, moyennes et bulletins pour un établissement scolaire béninois.

## Déployer gratuitement sur GitHub Pages 

1. Créez un compte sur [github.com](https://github.com) si vous n'en avez pas.
2. Cliquez sur **New repository** (nouveau dépôt). Donnez-lui un nom, par exemple `scolanote`. Laissez-le **Public**.
3. Une fois le dépôt créé, cliquez sur **Add file → Upload files**, puis déposez le fichier `index.html` de ce projet.
4. Cliquez sur **Commit changes** pour valider l'envoi.
5. Allez dans **Settings → Pages** (menu de gauche).
6. Dans **Build and deployment → Source**, choisissez **Deploy from a branch**.
7. Dans **Branch**, sélectionnez `main` et le dossier `/ (root)`, puis **Save**.
8. Après une minute ou deux, votre site sera en ligne à une adresse du type :
   `https://VOTRE-NOM-UTILISATEUR.github.io/scolanote/`

Partagez ce lien avec vos professeurs, élèves ou parents.

## Important — à savoir pour cette version de test

- Les données (notes, comptes utilisateurs) sont enregistrées **dans le navigateur de chaque personne** (via `localStorage`), pas sur un serveur partagé.
- Cela veut dire que **chaque appareil a ses propres données** : si un professeur remplit des notes sur son téléphone, vous ne les verrez pas automatiquement sur votre ordinateur.
- C'est volontaire pour cette étape de test — aucune configuration de base de données n'est nécessaire, et l'hébergement reste 100% gratuit.
- Si les données sont effacées (cache du navigateur vidé, navigation privée, changement d'appareil), elles sont perdues. Pensez à ne pas utiliser la navigation privée pour ce site pendant les tests.
- Quand vous serez prêt à passer à un vrai partage de données entre plusieurs utilisateurs et appareils, il faudra brancher une base de données gratuite (par exemple Firebase ou Supabase) — je peux vous accompagner sur cette étape le moment venu.

## Compte administrateur par défaut

- Identifiant : `admin`
- Mot de passe : `admin123`

Changez ce mot de passe dès la première connexion, dans l'onglet **Utilisateurs**.
