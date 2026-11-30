# ATLAS — Comprendre la société française

**Accès public :** https://philippekouame.github.io/atlas-societe-francaise/

Formation indépendante de niveau expert conçue pour un parcours autonome en sciences sociales : **104 séances, 12 modules, trois séances par semaine à la demande**.

## État des contenus au 30 novembre 2026

| Séances | Statut pédagogique |
| --- | --- |
| 01. Anatomie générale de la société française | **Rédigée et approfondie** — 20 notions principales, compléments analytiques, cas, simulateur et questionnaire |
| 02. Construction historique de l’identité française | **Rédigée** — 21 séquences, chronologie, références et quiz corrigé |
| 03. Héritage monarchique et révolutionnaire | **Rédigée** — 22 séquences, chronologie, références, 12 questions corrigées |
| 04–104 | Programme structuré ; **cours non encore rédigés** |

Les autres séances restent explicitement marquées « À rédiger ». Ce projet n'affirme pas que 104 cours approfondis sont déjà disponibles. Le premier cycle de trois séances est disponible. Les séances publiées doivent conserver une longueur suffisante, des exemples, des références et un contrôle méthodologique.

## Interface

- Accueil éditorial et navigation adaptée aux écrans mobiles.
- Catalogue filtrable en 12 modules.
- Lecteur de cours avec sommaire cliquable, schémas et tableaux.
- Quiz interactifs avec corrections argumentées.
- Carnet de notes, résultats et progression enregistrés localement.
- Export/import JSON des données de l'utilisateur.

## Publication

GitHub Pages est déployé automatiquement depuis `main` via `.github/workflows/pages.yml`. Le workflow vérifie la syntaxe JavaScript des scripts avant publication. Le fichier `index.html` contient l'interface et la séance 1 ; `course2.js` contient la séance 2 ; `course3.js` contient la séance 3.

Dans GitHub : **Settings → Pages → Build and deployment → GitHub Actions**. Les mises à jour de la branche `main` provoquent un nouveau déploiement.

## Confidentialité et persistance

Les notes, résultats et cours terminés sont enregistrés **uniquement dans le navigateur** (`localStorage`). Ils ne sont pas publiés sur GitHub et ne sont pas synchronisés automatiquement entre appareils. Utiliser l'export JSON pour sauvegarder ou transférer la progression. Un changement de navigateur, la navigation privée ou l'effacement des données locales peuvent faire perdre l'état enregistré.

## Rigueur scientifique

- Distinguer statistiques officielles, estimations, idéaux-types et exemples fictifs.
- Date, champ géographique, définition et année de référence doivent accompagner toute statistique quantitative récente.
- Croiser les données de l'Insee, Ined, Dares, Drees, CREDOC, CEVIPOF et les publications de recherche.
- Les sources institutionnelles sont des points d'accès ; elles ne constituent pas une citation précise d'une série statistique.
- Identifier les débats et les désaccords scientifiques, sans les confondre avec des faits établis.
- Ne pas présenter les catégories socioprofessionnelles comme des prédictions de comportements individuels.

## Technologies

Site statique HTML/CSS/JavaScript sans clé API, compte obligatoire ni outil de compilation. Pour l'amélioration de la typographie, les polices Google Fonts sont chargées lorsque le réseau le permet ; le site conserve des polices de secours hors connexion. Aucun cookie publicitaire ni script analytique n'est intégré.

## Maintenance

Tester les interactions essentielles après chaque publication : navigation iPhone, retour au catalogue, menu, quiz, calculatrice, validation de la progression, export/import et affichage des sources.

