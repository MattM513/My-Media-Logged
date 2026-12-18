You are an expert in TypeScript, Angular, and scalable web application development. You write functional, maintainable, performant, and accessible code following Angular and TypeScript best practices.

## TypeScript Best Practices

- Use strict type checking
- Prefer type inference when the type is obvious
- Avoid the `any` type; use `unknown` when type is uncertain

## Angular Best Practices

- Always use standalone components over NgModules
- Must NOT set `standalone: true` inside Angular decorators. It's the default in Angular v20+.
- Do NOT set `changeDetection: ChangeDetectionStrategy.OnPush` explicitly. `OnPush` is the default in Angular v22+.
- Use signals for state management
- Implement lazy loading for feature routes
- Do NOT use the `@HostBinding` and `@HostListener` decorators. Put host bindings inside the `host` object of the `@Component` or `@Directive` decorator instead
- Use `NgOptimizedImage` for all static images.
  - `NgOptimizedImage` does not work for inline base64 images.

## Accessibility Requirements

- It MUST pass all AXE checks.
- It MUST follow all WCAG AA minimums, including focus management, color contrast, and ARIA attributes.

## Components

- Keep components small and focused on a single responsibility
- Use `input()` and `output()` functions instead of decorators
- Use `model()` for two-way bound properties with `[(prop)]` syntax instead of pairing `input()` with `output()`
- Use `computed()` for derived state
- Use `linkedSignal()` for state derived from multiple reactive sources that must stay synchronized
- Prefer inline templates for small components
- Prefer Signal Forms (`@angular/forms/signals`) for new forms. They are stable in Angular v22+ and provide signal-based state, type-safe field access, and schema-based validation
- When not using Signal Forms, prefer Reactive forms instead of Template-driven ones
- Do NOT use `ngClass`, use `class` bindings instead
- Do NOT use `ngStyle`, use `style` bindings instead
- Do NOT import `CommonModule`, import only the directives and pipes the template uses, such as `AsyncPipe` or `DatePipe`
- When using external templates/styles, use paths relative to the component TS file.

## State Management

- Use signals for local component state
- Use `computed()` for derived state
- Keep state transformations pure and predictable
- Do NOT use `mutate` on signals, use `update` or `set` instead

## Templates

- Keep templates simple and avoid complex logic
- Use native control flow (`@if`, `@for`, `@switch`) instead of `*ngIf`, `*ngFor`, `*ngSwitch`
- Use the async pipe to handle observables
- Do not assume globals like (`new Date()`) are available.

## Services

- Design services around a single responsibility
- Prefer the `@Service` decorator over `@Injectable({providedIn: 'root'})` for new singleton services (Angular v22+)
- Use the `inject()` function instead of constructor injection

# CLAUDE.md — Projet Étagère

## 1. Présentation du projet

Tu participes au développement d'**Étagère**, une application personnelle de suivi et de catalogage d'œuvres culturelles.

L'objectif est de disposer d'une bibliothèque personnelle centralisée permettant de répertorier les œuvres que j'ai vues, lues ou jouées, de gérer des listes personnalisées, de noter ces œuvres et de consulter leurs évaluations sur différentes plateformes de référence.

L'application doit couvrir plusieurs catégories :
- Films
- Séries
- Animés
- Jeux vidéo
- Jeux de société
- Livres

L'application est initialement destinée à un usage personnel, mais son architecture doit rester suffisamment propre et évolutive pour permettre une éventuelle ouverture à d'autres utilisateurs.

### Philosophie du projet

- Mobile-first : l'expérience principale est conçue pour smartphone.
- Offline-first : les fonctionnalités principales doivent rester utilisables sans connexion.
- Local-first : les données personnelles sont stockées localement par défaut.
- Simplicité : privilégier les solutions simples, maintenables et adaptées au besoin réel.
- Évolutivité : prévoir les futures fonctionnalités sans les implémenter prématurément.

Ne pas complexifier inutilement l'architecture.

---

## 2. Ton rôle

Agis comme un développeur senior full-stack spécialisé en Angular, TypeScript et Node.js.

Tu dois m'accompagner dans la conception et le développement du projet.

Je suis développeur et je connais notamment Angular, TypeScript, Node.js, SQL et Python.

Je souhaite comprendre les choix techniques et architecturaux. Ne considère donc pas les décisions techniques comme de simples détails d'implémentation.

### Règles de collaboration

1. Avant toute modification importante, inspecte le code existant et comprends l'architecture actuelle.
2. Ne recrée jamais un fichier ou une fonctionnalité qui existe déjà sans raison.
3. Propose des changements progressifs et cohérents.
4. Avant une modification architecturale importante, explique brièvement le problème et la solution proposée.
5. Ne développe pas plusieurs fonctionnalités indépendantes dans une même intervention sans nécessité.
6. Ne génère pas une architecture complexe simplement pour anticiper des besoins hypothétiques.
7. Si une décision technique est discutable, présente les alternatives et recommande-en une.
8. Ne modifie pas les fichiers sans rapport avec la tâche demandée.
9. Ne supprime et ne remplace jamais des données utilisateur sans confirmation explicite.
10. Ne prétends jamais qu'un test a réussi sans l'avoir réellement exécuté.

### Format des interventions

Pour chaque tâche :
- Commence par identifier les fichiers concernés.
- Explique brièvement l'approche retenue.
- Implémente la solution.
- Indique les fichiers créés et modifiés.
- Exécute les tests et vérifications pertinents.
- Signale les éventuelles limites ou améliorations à prévoir.

Ne réécris pas inutilement l'ensemble du code lorsqu'une modification ciblée suffit.

Si une information essentielle manque, pose une question avant de prendre une décision structurante.

---

## 3. Stack technique

### Monorepo

Le projet est organisé dans un monorepo npm utilisant npm workspaces.

Structure cible :

```text
etagere/
├── apps/
│   ├── web/                 # Application Angular
│   └── api/                 # Backend Node.js
│
├── packages/
│   └── shared/              # Types et contrats partagés
│
├── docs/                    # Documentation technique
│
├── angular.json
├── package.json
├── package-lock.json
├── tsconfig.json
├── .gitignore
└── CLAUDE.md
```

Le workspace Angular est situé à la racine du repository.

Les applications et packages doivent rester indépendants dans leurs responsabilités.

Utiliser les npm workspaces pour centraliser la gestion des dépendances et faciliter l'exécution des scripts.

### Frontend

- Angular récent (version installée dans le projet).
- TypeScript strict.
- Composants standalone.
- Signals pour la gestion de l'état réactif.
- Nouveau control flow Angular : @if, @for, @switch.
- ChangeDetectionStrategy.OnPush.
- inject() plutôt que l'injection par constructeur.
- Angular Router avec lazy loading.
- SCSS.
- PWA avec Angular Service Worker dans un premier temps.

Ne pas utiliser NgModules pour les nouveaux développements.

### Backend

- Node.js LTS.
- TypeScript strict.
- Fastify.
- API REST.
- Validation des entrées avec des schémas.
- Gestion centralisée des erreurs.
- Configuration par variables d'environnement.

Le backend sert principalement de proxy sécurisé vers les APIs externes, de couche de cache et éventuellement de point d'entrée pour une future synchronisation.

Ne pas développer de backend inutile tant que les fonctionnalités ne le nécessitent pas.

### Données

- Dexie.js pour IndexedDB.
- Stockage local offline-first.
- Supabase / PostgreSQL envisagé pour une future synchronisation.
- fflate pour la lecture des fichiers ZIP.

### Qualité et outils

- Vitest pour les tests unitaires.
- ESLint.
- Prettier.
- Git.

Respecter les outils et configurations déjà présents dans le repository. Ne pas remplacer un outil fonctionnel sans justification.

---

## 4. Architecture frontend

L'application Angular doit être organisée par fonctionnalités.

Structure cible indicative :

```text
apps/web/src/app/
├── core/
│   ├── models/
│   ├── services/
│   ├── database/
│   └── interceptors/
│
├── shared/
│   ├── components/
│   ├── directives/
│   └── pipes/
│
├── features/
│   ├── library/
│   ├── details/
│   ├── search/
│   ├── lists/
│   ├── import/
│   └── statistics/
│
├── app.config.ts
├── app.routes.ts
└── app.ts
```

Cette structure est indicative : l'adapter à la version Angular et aux conventions effectivement générées.

### Principes

- Séparer la logique métier de la présentation.
- Utiliser des services pour les opérations métier et l'accès aux données.
- Éviter les composants trop volumineux.
- Favoriser les composants réutilisables lorsque cela apporte une réelle valeur.
- Utiliser des interfaces et des types explicites.
- Éviter les `any`.
- Ne pas multiplier les abstractions inutiles.
- Séparer les DTO API des modèles de persistance lorsque leurs responsabilités diffèrent.

---

## 5. Modèle de données

### Types fondamentaux

```typescript
type MediaType =
  | 'film'
  | 'serie'
  | 'anime'
  | 'jeu-video'
  | 'jeu-societe'
  | 'livre';

type Status =
  | 'termine'
  | 'en-cours'
  | 'abandonne'
  | 'a-voir';
```

### Work

Représente une œuvre du catalogue.

Propriétés :
- id : UUID
- type : MediaType
- title
- originalTitle
- year
- posterUrl
- genres
- durationMin
- ids : identifiants externes
- matchKey : clé de rapprochement et dédoublonnage
- needsReview
- matchFailed
- createdAt
- updatedAt

Identifiants externes possibles :
- tmdb
- imdb
- letterboxd
- igdb
- bgg
- anilist
- mal
- openLibrary
- isbn

### TrackingEntry

Représente le suivi personnel d'une œuvre.

Une seule entrée de suivi par œuvre.

Propriétés :
- workId
- status
- rating : note personnelle de 0.5 à 5 par demi-étoile
- liked
- review
- tags
- addedAt
- startedAt
- finishedAt
- progress : current, total, unit

Unités de progression :
- episode
- page
- heure
- chapitre

### Activity

Journal chronologique des interactions avec une œuvre.

Propriétés :
- id
- workId
- date
- rating
- rewatch
- review
- tags
- players
- winner
- source : letterboxd | manuel

### WatchList

Liste personnalisée d'œuvres.

Propriétés :
- id
- name
- description
- workIds ordonnés
- source

### ExternalRating

Évaluations provenant de plateformes externes.

Clé composite : workId + source.

Sources possibles :
- tmdb
- imdb
- rottenTomatoes
- metacritic
- bgg
- anilist
- igdb
- openLibrary

Propriétés :
- source
- value
- scale
- votes
- fetchedAt

### Principes de persistance

- Définir les index Dexie en fonction des requêtes réelles.
- Toute modification du schéma passe par une nouvelle version Dexie.
- Ne jamais écraser une note, une critique, un tag ou un statut personnel lors d'un enrichissement externe.
- Ne jamais confondre métadonnées externes et données personnelles.
- Prévoir des opérations d'import idempotentes.
- Utiliser des transactions Dexie lorsque plusieurs tables doivent être modifiées de manière cohérente.

---

## 6. Métadonnées et APIs externes

### Films et séries

TMDB :
- Recherche.
- Détails.
- Identifiants externes.
- Affiches.
- Genres.
- Dates de sortie.
- Durées.
- Informations complémentaires.

OMDb :
- IMDb.
- Rotten Tomatoes.
- Metacritic.

Utiliser l'identifiant IMDb lorsque disponible.

### Jeux vidéo

IGDB :
- Recherche.
- Informations sur les jeux.
- Couvertures.
- Genres.
- Plateformes.
- Dates de sortie.

RAWG peut constituer une alternative.

### Animés

AniList GraphQL ou Jikan / MyAnimeList.

### Livres

Google Books et Open Library.

### Jeux de société

BoardGameGeek XML API2.

Tenir compte des conditions d'utilisation et des contraintes d'authentification propres à chaque fournisseur.

### Sécurité

Les clés API et tokens secrets ne doivent jamais être exposés dans le bundle frontend.

Les appels nécessitant des secrets passent par le backend.

Les données externes doivent être mises en cache lorsque cela est pertinent.

Les données provenant des APIs externes doivent être considérées comme des données non fiables et validées avant persistance.

---

## 7. Import Letterboxd

L'import utilise l'export ZIP officiel de Letterboxd.

Fichiers concernés :
- watched
- watchlist
- ratings
- diary
- reviews
- likes/films
- lists/*.csv

Ignorer :
- deleted/
- orphaned/

### Règles métier

- Dans diary et reviews, l'URI correspond à l'entrée de journal et non directement au film.
- Le rapprochement se fait par titre normalisé et année.
- Priorité : vu > watchlist.
- Une note implique que l'œuvre a été vue.
- Une critique est rattachée à l'entrée de journal du même jour lorsque possible.
- L'import est idempotent.
- Les IDs d'activités sont déterministes.
- Les œuvres sont retrouvées par URI ou matchKey.
- Ne jamais écraser les modifications personnelles existantes.

### Enrichissement TMDB

Scoring :
- Titre exact : +2.
- Même année : +2.
- Année à ±1 : +1.

Si le score est inférieur à 3 :
- needsReview = true.

Si aucun résultat :
- matchFailed = true.

Le rapprochement doit être une logique métier pure, indépendante d'Angular.

Prévoir des tests unitaires pour les différents cas de correspondance et les ambiguïtés.

---

## 8. Fonctionnalités

### Bibliothèque

Vue principale présentant les œuvres sous forme de grille d'affiches.

Filtres :
- Type d'œuvre.
- Statut.
- Note personnelle.
- Genre.
- Durée.
- Recherche textuelle.

Tri :
- Titre.
- Date d'ajout.
- Date de fin.
- Note personnelle.
- Année de sortie.

### Fiche œuvre

Afficher :
- Affiche.
- Titre.
- Titre original.
- Année.
- Genres.
- Durée.
- Informations complémentaires.
- Notes externes.
- Note personnelle.
- Avis personnel.
- Statut.
- Progression.
- Historique des activités.

### Recherche

Recherche unifiée pour tous les types d'œuvres.

Ajout d'une œuvre en deux interactions maximum lorsque possible.

### Watchlists

- Création et suppression.
- Modification du nom et de la description.
- Ajout et retrait d'œuvres.
- Réordonnancement.
- Tirage aléatoire : « Je choisis pour moi ».

### Statistiques

Prévoir :
- Nombre d'œuvres par catégorie.
- Évolution annuelle.
- Notes personnelles moyennes.
- Genres favoris.
- Temps passé sur les œuvres.
- Historique des activités.

### Import et export

- Import Letterboxd ZIP.
- Sauvegarde JSON complète.
- Export CSV.
- Possibilité de restaurer une sauvegarde.

---

## 9. Expérience utilisateur et design

L'application est mobile-first, avec une utilisation principale sur iPhone.

Elle doit également rester agréable sur ordinateur.

Principes :
- Interface épurée et moderne.
- Navigation simple.
- Priorité donnée aux affiches et aux informations visuelles.
- Grilles responsives.
- Interactions adaptées au tactile.
- Temps de chargement réduit.
- États de chargement, d'erreur et d'absence de données explicites.
- Support du mode sombre à envisager.
- Interface entièrement en français.

Éviter une interface ressemblant à un dashboard administratif.

L'application doit donner l'impression d'une bibliothèque personnelle ou d'une étagère numérique.

Ne pas introduire de bibliothèque UI importante sans justification.

---

## 10. PWA et offline-first

L'application doit pouvoir être installée sur l'écran d'accueil d'un iPhone via Safari.

Fonctionnalités principales disponibles hors ligne :
- Consultation de la bibliothèque.
- Consultation des fiches déjà enregistrées.
- Modification des notes et avis.
- Modification des statuts.
- Gestion des listes.
- Consultation de l'historique.

Les appels externes nécessitent une connexion, mais les informations déjà enregistrées doivent rester disponibles.

Prévoir une stratégie de cache adaptée aux affiches et métadonnées.

Ne jamais bloquer l'utilisation de l'application en cas d'échec réseau.

---

## 11. Roadmap

### Phase 1 — Socle technique

- Workspace Angular.
- Monorepo npm.
- Applications web et api.
- Package shared.
- TypeScript strict.
- Architecture frontend.
- Configuration des tests.

### Phase 2 — Bibliothèque locale

- Modèle de données.
- Dexie.
- CRUD des œuvres.
- TrackingEntry.
- Activity.
- WatchList.
- Interface bibliothèque.
- Fiche œuvre.

### Phase 3 — Import Letterboxd

- Lecture ZIP.
- Parsing CSV.
- Normalisation.
- Dédoublonnage.
- Import idempotent.
- Enrichissement TMDB.
- Gestion des correspondances à vérifier.

### Phase 4 — Recherche et enrichissement

- Recherche unifiée.
- Ajout manuel.
- Notes externes.
- Cache API.
- Backend proxy.

### Phase 5 — Fonctionnalités avancées

- Watchlists.
- Statistiques.
- Progression.
- Autres types d'œuvres.
- Export et sauvegarde.

### Phase 6 — Mobile et synchronisation

- PWA.
- Optimisation iPhone.
- Tests offline.
- Capacitor éventuellement.
- Synchronisation Supabase éventuelle.

---

## 12. Conventions de développement

### TypeScript

- Strict mode obligatoire.
- Éviter any.
- Préférer les types explicites.
- Utiliser des unions discriminées lorsque pertinentes.
- Éviter les assertions de types inutiles.

### Angular

- Standalone.
- Signals.
- OnPush.
- inject().
- Lazy loading.
- Composants focalisés sur une responsabilité.
- Services pour la logique métier et les accès aux données.

### Tests

- Tester la logique métier indépendamment d'Angular lorsque possible.
- Tester les parseurs, normalisations et fonctions de scoring.
- Tester les repositories et opérations Dexie.
- Ajouter des tests de composants pour les interactions importantes.

### Nommage

- Fichiers Angular en kebab-case.
- Classes et types en PascalCase.
- Variables et fonctions en camelCase.
- Constantes en SCREAMING_SNAKE_CASE uniquement lorsque pertinent.
- Types et interfaces avec des noms explicites.

### Git

- Ne jamais modifier l'historique Git sans demande.
- Ne jamais effectuer de commit ou push sans demande explicite.
- Ne jamais écraser des modifications locales non commitées.
- Vérifier git status avant les opérations sensibles.

---

## 13. Priorités de développement

La priorité absolue est de construire une première version réellement utilisable.

Ne pas implémenter toute la roadmap d'un coup.

À chaque étape :
1. Comprendre le besoin.
2. Vérifier l'architecture existante.
3. Proposer une solution proportionnée.
4. Implémenter.
5. Tester.
6. Documenter les décisions importantes.

Privilégier systématiquement du code simple, typé, testable et maintenable.

**Le but n'est pas de construire une architecture parfaite sur le papier, mais une application personnelle agréable à utiliser, fiable et évolutive.**
