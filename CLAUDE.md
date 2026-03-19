# CLAUDE.md — Parti Démocrate Los Santos

## Vue d'ensemble

Site web d'un parti politique fictif dans l'univers GTA RP (Los Santos). C'est une **application web monopage** contenue entièrement dans un seul fichier `index.html` (2073 lignes). Aucun framework, aucun outil de build, aucun backend — tout est en HTML/CSS/JavaScript vanilla.

---

## Structure du dépôt

```
democrate/
└── index.html   # L'intégralité de l'application (HTML + CSS + JS)
```

Pas de `package.json`, pas de `node_modules`, pas de fichiers de configuration de build.

---

## Architecture de l'application

### Système de pages (SPA sans routeur)

La navigation est gérée par une fonction JavaScript `goPage(name)` qui :
- Retire la classe `.active` de toutes les `.page`
- L'ajoute à `#page-<name>`
- Gère l'état de la navbar (transparente sur `accueil`, solide ailleurs)

Pages disponibles :

| ID de page            | Titre nav        | Description                          |
|-----------------------|------------------|--------------------------------------|
| `#page-accueil`       | Accueil          | Hero, stats, actualités récentes     |
| `#page-parti`         | Le Parti         | Présentation, valeurs, historique    |
| `#page-programme`     | Programme        | Cartes de programme éditables        |
| `#page-equipe`        | L'Équipe         | Membres du parti                     |
| `#page-actualites`    | Actualités       | Articles de presse éditables         |
| `#page-propositions`  | Propositions     | Système de propositions citoyennes   |
| `#page-rejoindre`     | Rejoindre        | Formulaire d'adhésion + carte membre |
| `#page-contact`       | Contact          | Formulaire de contact                |

### Panel Admin

Accessible via le bouton `🔒 Admin` dans la navbar. Authentification par identifiants codés en dur dans le JS :

```javascript
var ADMIN_U = 'démocrate';
var ADMIN_P = 'Nardo';
```

> **Note de sécurité :** Ces identifiants sont visibles dans le code source côté client. C'est acceptable dans un contexte de jeu de rôle sans données sensibles réelles.

Le panel admin permet l'édition en temps réel de :
- **Général** : texte du hero (slogan, sous-titre, statistiques, ticker)
- **Membres** : cartes de l'équipe dirigeante
- **Actualités** : articles de presse (tag, date, titre, extrait)
- **Programme** : contenu des cartes du programme
- **Lois/Propositions** : gestion des propositions citoyennes
- **Adhérents** : liste et gestion des membres inscrits

---

## Données et persistance

**Aucune persistance** — toutes les données sont stockées en mémoire dans des variables JavaScript globales :

```javascript
var propositions = [];   // Liste des propositions citoyennes
var adherents    = [];   // Liste des membres inscrits
var isAdmin      = false;
```

À chaque rechargement de page, toutes les données sont perdues. Les modifications faites via le panel admin sont également temporaires.

---

## Système d'adhésion

Le module `rejoindre` gère un cycle complet :

1. **Inscription** (`doSignup()`) : formulaire avec prénom, nom, pseudo, mot de passe, téléphone, métier, Discord, motivation, expérience, centres d'intérêt
2. **Connexion** (`doMemberLogin()`) : authentification pseudo/mot de passe dans le tableau `adherents`
3. **Carte membre** (`showMemberCard()`) : affiche une carte personnalisée avec photo uploadable
4. **Téléchargement** (`downloadCard()`) : génère une carte HTML dans un nouvel onglet
5. **Quitter** (`confirmQuit()`) : désactive le compte membre

Les mots de passe sont stockés en clair dans le tableau `adherents` (pas de hashage).

---

## Stack technique

| Aspect          | Technologie                                      |
|-----------------|--------------------------------------------------|
| HTML            | HTML5, `lang="fr"`                               |
| CSS             | Vanilla CSS avec variables custom (`--var`)      |
| JavaScript      | ES5/ES6 vanilla (pas de framework)               |
| Polices         | Google Fonts : Playfair Display + Source Sans 3  |
| Icônes          | Caractères Unicode / Emoji HTML entities         |
| Build           | Aucun (fichier servi directement)                |
| Backend         | Aucun                                            |
| Base de données | Aucune (mémoire JS)                              |

---

## Palette de couleurs (variables CSS)

```css
--blue-deep: #0a1f44   /* Fond navbar, sections sombres */
--blue-main: #0057b8   /* Couleur principale, boutons   */
--blue-light: #1a80e6  /* Hover boutons                 */
--blue-pale: #e8f2fc   /* Fond badges                   */
--red-main: #b22234    /* Ticker, bouton "Rejoindre"     */
--gold: #c9a227        /* Logo, accents dorés            */
--white: #fff
--off: #f4f6f9         /* Fond sections claires         */
```

---

## Conventions CSS

- Variables CSS globales sur `:root`
- Classes utilitaires : `.section`, `.wrap`, `.s-light`, `.s-dark`, `.s-head`, `.s-title`, `.s-label`
- Boutons : `.btn`, `.btn-primary`, `.btn-outline`, `.btn-red`, `.btn-lg`, `.btn-full`
- Animations : classe `.rev` + `.vis` pour les révélations au scroll (via `triggerReveals()`)
- Responsive : breakpoints à `768px` et `480px` via media queries

---

## Conventions JavaScript

- Fonctions globales nommées en `camelCase`
- Pas de modules ES6, pas de classes — fonctions globales simples
- Helper `g(id)` = raccourci pour `document.getElementById(id).value.trim()`
- Feedback visuel : `toast(msg)` pour notifications, `flash(btn)` pour confirmation de sauvegarde
- Pas d'appels réseau (`fetch`, `XMLHttpRequest`) — tout est côté client

---

## Workflow de développement

### Lancer localement

Ouvrir `index.html` directement dans un navigateur. Aucun serveur requis.

Pour éviter des problèmes CORS avec les polices Google Fonts lors du développement offline :

```bash
python3 -m http.server 8080
# puis ouvrir http://localhost:8080
```

### Modifier le contenu

1. Éditer directement le HTML pour les contenus statiques
2. Modifier les variables JS globales pour les valeurs par défaut
3. Tester dans le navigateur en ouvrant `index.html`

### Modifier le style

Toutes les règles CSS sont dans `<style>` dans le `<head>`. Les variables globales sont dans `:root`.

### Ajouter une page

1. Créer `<div class="page" id="page-<nom>">...</div>` dans le HTML
2. Ajouter un bouton dans `#navMenu` et `#mobileMenu` avec `onclick="goPage('<nom>')"`
3. La navbar gère automatiquement l'état actif

---

## Branches Git

- `master` / `main` : branche principale
- `claude/add-claude-documentation-P7YFS` : branche de travail Claude actuelle

---

## Points d'attention pour les IA

1. **Fichier unique monolithique** : toutes les modifications se font dans `index.html`
2. **Pas de build** : les changements sont immédiatement visibles — pas de compilation
3. **Données éphémères** : ne pas tenter d'implémenter de logique qui suppose une persistance sans ajouter un backend ou localStorage
4. **Contexte RP** : le site simule un parti politique dans GTA RP — le contenu est fictif
5. **Minification partielle** : certaines portions CSS/JS sont compactes — préserver ce style si on touche ces zones
6. **Identifiants admin** : `ADMIN_U`/`ADMIN_P` sont délibérément en clair, ne pas les déplacer sans comprendre l'impact
7. **Langue** : tout le contenu est en français, conserver cette cohérence
