# Promoteur Pilotage Carbon

Application web de pilotage d’opérations de promotion immobilière, structurée autour d’une méthode itérative en **14 étapes** et de **11 gates décisionnels**. L’interface utilise **IBM Carbon Design System** afin de fournir un cockpit homogène pour la gouvernance, la faisabilité, la finance, les risques, la commercialisation et la clôture des projets.

## Finalité

Le produit traduit une méthodologie de promotion immobilière en système de gestion opérationnel. Il permet de tester simultanément le foncier, l’urbanisme, le programme, les coûts, le financement, les ventes, la trésorerie et la stratégie de sortie, plutôt que de les traiter comme une chaîne rigide de tâches.

Le principe directeur est le suivant :

> Cadrer → Identifier → Vérifier → Programmer → Modéliser → Acquérir → Concevoir → Chiffrer → Financer → Commercialiser → Contractualiser → Construire → Livrer → Sortir et clôturer

Chaque étape comporte un objectif, des travaux, des livrables et une décision formelle : poursuivre, corriger, suspendre ou abandonner.

## Modules disponibles

| Module | Fonctions principales |
|---|---|
| **Cockpit** | Synthèse du projet actif, KPIs, alertes, jalon courant, risques, documents et décisions récentes |
| **Opérations** | Portefeuille de projets, sélection du projet actif, création et mise à jour d’une opération |
| **Méthodologie** | Parcours complet des 14 étapes, livrables, règles de gate, avancement et décisions |
| **Finance** | Hypothèses, bilan de promotion, valeur foncière résiduelle, seuil de rentabilité, trésorerie, sensibilités, contrôles et versions |
| **Risques** | Registre des risques, criticité, probabilité, impact, propriétaire, mesures, contingence et carte thermique |
| **Commercial** | Inventaire des unités, réservations, ventes, livraisons, annulations, encaissements et stock |
| **Go / No-Go** | Matrice de décision à huit dimensions et registre des décisions de gouvernance |
| **Data room** | Registre documentaire, typologie, statut, caractère critique, responsable et échéance |

## Modèle financier

Le moteur couvre notamment :

- recettes de vente et recettes annexes ;
- coûts fonciers, travaux, honoraires, marketing, financement, fiscalité et aléas ;
- bénéfice de promotion ;
- marge sur recettes et rendement sur coûts ;
- valeur foncière résiduelle ;
- prix de vente au seuil de rentabilité ;
- trésorerie mensuelle et besoin maximal de financement ;
- capacité de financement et marge de liquidité ;
- scénarios de sensibilité prix de vente / coût de construction ;
- versions V0 à V5, forecast mensuel et réalisé final ;
- rapprochements automatiques des recettes, coûts, mouvements de trésorerie et surfaces.

Le modèle est volontairement transparent et déterministe. Il constitue une base de pilotage et de prototypage, pas une validation bancaire, comptable, fiscale ou réglementaire.

## Stack technique

- React 19
- Vite 8
- `@carbon/react`
- `@carbon/icons-react`
- Sass
- Vitest
- Persistance locale avec `localStorage`
- GitHub Actions et GitHub Pages

## Installation locale

Prérequis : Node.js 22 ou une version compatible avec Vite 8.

```bash
npm ci
npm run dev
```

L’application est ensuite accessible à l’adresse affichée par Vite.

## Vérification

```bash
npm run check
```

Cette commande exécute les tests unitaires, puis produit le bundle de production.

Commandes disponibles :

```bash
npm run dev       # serveur de développement
npm run test      # tests unitaires
npm run build     # compilation de production
npm run preview   # prévisualisation du bundle
npm run check     # tests + compilation
```

## Déploiement GitHub Pages

Le workflow `.github/workflows/deploy-pages.yml` :

1. installe les dépendances avec `npm ci` ;
2. exécute les tests et la compilation ;
3. publie le dossier `dist` sur GitHub Pages.

Dans les paramètres du dépôt, la source de Pages doit être configurée sur **GitHub Actions**. Une publication est ensuite déclenchée à chaque push sur `main`, ou manuellement depuis l’onglet Actions.

## Architecture du code

```text
src/
├── App.jsx                     # shell Carbon, navigation et état global
├── components/ui.jsx           # composants d’interface partagés
├── data.js                     # méthodologie et données initiales
├── finance.js                  # calculs financiers et trésorerie
├── finance.test.js             # tests du moteur financier
├── utils.js                    # formatage et persistance locale
├── styles.scss                 # styles applicatifs et responsive
└── pages/
    ├── DashboardPage.jsx
    ├── PortfolioPage.jsx
    ├── ProcessPage.jsx
    ├── FinancePage.jsx
    ├── RisksPage.jsx
    ├── SalesPage.jsx
    ├── GovernancePage.jsx
    └── DocumentsPage.jsx
```

## Persistance et données

Cette version est un **MVP front-end**. Les données sont enregistrées dans le navigateur. Elles ne sont ni synchronisées entre utilisateurs, ni stockées dans une base centrale.

Pour une mise en production multi-utilisateur, les évolutions prioritaires sont :

- authentification et contrôle d’accès par rôle ;
- API et base de données transactionnelle ;
- journal d’audit immuable ;
- workflow d’approbation et signatures ;
- stockage documentaire sécurisé avec versionnement ;
- moteur financier paramétrable par juridiction ;
- intégration bancaire, comptable, CRM, GED et outils chantier ;
- gestion multi-devise, TVA et fiscalité ;
- tests end-to-end, observabilité, sauvegardes et reprise après incident.

## Précautions métier

Les paramètres, ratios et termes réglementaires doivent être adaptés à la juridiction du projet. Les validations réservées aux professionnels réglementés restent nécessaires : avocat, notaire, fiscaliste, expert-comptable, architecte, ingénieur, économiste de la construction, évaluateur et prêteur.

Les fichiers ajoutés dans la data room sont représentés par leurs **métadonnées** dans ce MVP ; aucun binaire n’est envoyé vers un serveur.

## Design system et licences

L’application consomme les paquets officiels IBM Carbon. Carbon Design System est distribué sous licence Apache-2.0. Le code propre à ce dépôt est distribué sous licence MIT, voir `LICENSE`.
