# Gestion d'un cabinet médical — API Express + MongoDB

Projet d'intégration de 3e année de Licence (développement web et multimédia, ISET Djerba), réalisé en groupe de quatre.
API REST d'un cabinet médical : CRUD des 12 classes du diagramme de classes, connexion par jeton JWT, ordonnance PDF.
La facturation est hors périmètre.

Référence : les livrables présentés à l'encadrante (cahier des charges avec BF-01 à BF-30, RG-01 à RG-23, BNF-01 à
BNF-14 ; diagrammes UML ; 17 maquettes). Citer le numéro du besoin ou de la règle dans les commentaires et les tests.

Le code sera présenté et défendu devant l'encadrante : privilégier un code clair et conventionnel plutôt qu'astucieux,
commenté en français, et expliquer brièvement chaque choix.

La première version (application web Laravel) est archivée dans le tag `laravel-v1` et la branche `archive/laravel` :
ne plus la modifier.

## Stack

- Node.js 22 ou plus, Express 5 (CommonJS : `require`)
- Mongoose 9 et MongoDB Atlas (base `cabinet_medical`) ; MongoDB local accepté en secours
- bcryptjs (mots de passe), jsonwebtoken (JWT), pdfkit (ordonnance), morgan (journal des requêtes)
- Tests : `node:test` + supertest dans `tests/` ; collection Postman dans `postman/`
- CI : GitHub Actions (`.github/workflows/api-express.yml`) à chaque push et pull request : service `mongo:8`,
  `npm test`, `npm run seed`, puis toute la collection Postman avec newman

## Commandes

```bash
npm install
cp .env.example .env    # Windows : copy .env.example .env — MONGODB_URI = chaîne Atlas
npm run seed            # vide puis remplit la base de démo (base commune : prévenir le groupe)
npm run dev             # http://localhost:3000/api, relancé à chaque modification
npm start               # sans relance automatique
npm test                # tests ; ceux du CRUD exigent MONGODB_URI_TEST (nom de base contenant « test »)
node --check src/app.js # vérifie la syntaxe d'un fichier
```

Variables de `.env` : `MONGODB_URI`, `PORT` (3000), `JWT_SECRET` (obligatoire en production), `JWT_DUREE` (2h),
`DNS_SERVEURS` (en cas d'erreur DNS d'Atlas), `MONGODB_URI_TEST`.

Comptes de démonstration (mot de passe `password`) : `admin@cabinet.test`, `secretaire@cabinet.test`,
`medecin@cabinet.test` (aussi `m.saidi@…`, `l.ammar@…`), `patient@cabinet.test` ; `h.mabrouk@cabinet.test` est
désactivé.

## Organisation

```text
server.js            lit .env, se connecte à MongoDB (config/db.js), puis app.listen()
src/app.js           express.json(), morgan, routes sous /api, puis 404 et gestionnaire d'erreurs
src/routes/          un fichier par classe + index.js (URL en français, au pluriel)
src/controllers/     un contrôleur par classe : lister, afficher, creer, modifier, supprimer
src/models/          un schéma par classe + enums.js, validateurs.js (doitExister), index.js
src/middlewares/     erreurs.js (routeIntrouvable, gestionErreurs), authentification.js (exigerConnexion)
src/utils/           ErreurApi, choisir (liste blanche des champs), dates, jeton (JWT)
scripts/seed.js      données de démonstration fictives
tests/               *.test.js + aide.js (connexion à la base de test, vidée avant chaque test)
postman/             collection Postman (dossiers 00 à 14, variables {{baseUrl}}, {{jeton}}, identifiants)
```

Ressources : `/api/utilisateurs`, `/api/patients`, `/api/medecins`, `/api/specialites`, `/api/dossiers-medicaux`,
`/api/rendez-vous`, `/api/indisponibilites`, `/api/disponibilites`, `/api/historiques-etats`, `/api/consultations`,
`/api/notifications`, `/api/parametres-cabinet`. Le détail des routes est dans `README.md`.

## Modèle de données

- Noms de classes, champs, URL et messages en français, comme le diagramme de classes.
- Énumérations dans `src/models/enums.js` (`Role`, `EtatRendezVous`, `TypeNotification`, `JourSemaine`, `Genre`),
  stockées en texte et imposées par l'option `enum` des schémas.
- Héritage Utilisateur → Patient, Medecin par discriminateurs (clé `role`, une seule collection `utilisateurs`) ;
  un compte du personnel se crée avec `new Utilisateur()` + `save()` (pas `create()`).
- Références (ObjectId + `ref`) plutôt que documents imbriqués ; `doitExister` vérifie qu'une référence existe (400) ;
  compositions supprimées en cascade dans le contrôleur du parent.
- Mot de passe haché dans `pre('save')`, `select: false`, jamais renvoyé (`toJSON`).
- États d'un rendez-vous (RG-17) : `TRANSITIONS` ; on change l'état seulement avec `changerEtat()`
  (`PATCH /api/rendez-vous/:id/etat`), qui crée la ligne d'historique (RG-23). `etat` n'est pas modifiable par `PUT`.
- Chevauchement (RG-12) : `debut1 < fin2` et `fin1 > debut2`, en ignorant les rendez-vous qui ne sont pas dans
  `ETATS_ACTIFS` (En attente, Confirmé). Dates envoyées avec le fuseau `+01:00`, enregistrées en UTC.
- Disponibilités : heures au format `HH:MM` (texte), par jour de la semaine.

## Rôles et droits d'accès

Connexion : `POST /api/utilisateurs/connexion` renvoie un jeton JWT (`sub`, `role`, 2 h). Le middleware
`exigerConnexion` lit `Authorization: Bearer <jeton>`, vérifie la signature et que le compte est toujours actif
(RG-02), puis met le compte dans `req.utilisateur`. Il protège aujourd'hui `GET /api/utilisateurs/moi` ; les routes
CRUD sont encore ouvertes (démonstration de la séance du 29/11/2026).

Matrice des droits en écriture (POST, PUT, PATCH, DELETE), reprise de l'application Laravel, à appliquer avec un
middleware `exigerRole(...roles)` placé après `exigerConnexion` (401 sans jeton, 403 si le rôle n'a pas le droit) :

| Ressource                                                      | ADMINISTRATEUR | SECRETAIRE | MEDECIN | PATIENT |
| -------------------------------------------------------------- | -------------- | ---------- | ------- | ------- |
| Utilisateurs (comptes du personnel, médecins), spécialités, paramètres du cabinet | oui | non | non | non |
| Patients, rendez-vous (dont changement d'état)                 | non            | oui        | oui     | non     |
| Dossiers médicaux, consultations (RG-21)                        | non            | non        | oui     | non     |
| Disponibilités, indisponibilités                                | non            | non        | oui     | non     |

Historiques d'états et notifications : écrits par le serveur (`changerEtat()`) ; leurs droits en écriture sont à
fixer avec l'étape d'autorisation. La connexion (`POST /connexion`) reste ouverte. Tenir à jour ce tableau, les tests
et la collection Postman ensemble.

## Conventions de code

- Contrôleurs minces : lire la requête, appeler le modèle, répondre. Logique métier dans les modèles
  (`schema.methods`, validateurs) ou des fonctions réutilisables.
- Modifier avec `findById()` + `set()` + `save()` (validation et hooks relancés), pas `findByIdAndUpdate()`.
- Champs acceptés filtrés par `choisir()` (création, modification et filtres `req.query`).
- Erreurs : `throw new ErreurApi(code, message)` ; Express 5 les transmet à `gestionErreurs`
  (`ValidationError` et `CastError` → 400, doublon 11000 → 409). Messages en français.
- Codes : 200, 201 (création), 400, 401, 403, 404, 409. Une route fixe (`/connexion`) avant une route `/:id`.
- Indentation de 2 espaces (`.editorconfig`), point-virgule, apostrophes simples.
- Données de test et de démo fictives uniquement, jamais de vraies données de patients.
- Chaque règle métier (droits, conflits, transitions) a un test, et les requêtes Postman correspondantes.

## Workflow Git

- `main` est protégée : jamais de push direct, tout passe par une pull request relue par un autre membre du groupe,
  avec la CI au vert.
- Une branche par étape ou fonctionnalité : `feature/...`, `fix/...`, `docs/...`, `refactor/...`.
- Petits commits, messages en français au format `type: description`
  (`feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`). Exemple : `feat: créneaux libres d'un médecin`.
- `npm test` avant chaque commit ; `node --check` sur les fichiers modifiés.
- Ne jamais commiter `.env` ni `node_modules/`.
- Dans chaque pull request : résumer en français ce qui change et pourquoi, avec le résultat des tests.

## Façon de travailler

- Proposer le plan (routes, modèles, droits, tests) avant de coder une nouvelle fonctionnalité, puis attendre la
  validation.
- Avant toute suppression de fichiers, montrer la liste et attendre la validation.
- Avancer par petites étapes, un commit par étape cohérente, avec une brève explication du quoi et du pourquoi.

## Avancement

Fait : CRUD des 12 classes, héritage par discriminateurs, règles RG-02, RG-12, RG-17, RG-23, ordonnance PDF,
connexion JWT et `GET /api/utilisateurs/moi`, tests node:test, collection Postman, CI.

À venir (une branche et une pull request par fonctionnalité) : autorisation par rôle (`exigerRole`), créneaux libres
d'un médecin (RG-11, `GET /api/medecins/:id/creneaux?date=AAAA-MM-JJ`), documentation OpenAPI (`/api/docs`).

Répartition de la séance du 29/11/2026 : Mohamed Ali (Utilisateur, Patient, Medecin + JWT), Houssem (RendezVous,
HistoriqueEtat, Notification), Wassim (Specialite, Disponibilite, Indisponibilite), Sofiane (DossierMedical,
Consultation, ParametresCabinet).
