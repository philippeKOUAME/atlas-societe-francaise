# ATLAS — Comprendre la société française

**Plateforme en ligne :** https://philippekouame.github.io/atlas-societe-francaise/

Formation indépendante de sociologie, démographie, histoire, économie et science politique. **104 séances dans 12 modules, trois séances par semaine, à la demande**.

## Couverture éditoriale réelle

| Séances | État au 30 novembre 2026 |
| --- | --- |
| 1 — Anatomie générale de la société française | Cours approfondi et illustré, études de cas, méthodes et évaluation |
| 2 — Construction historique de l'identité française | Cours développé, 21 séquences, chronologie et 12 questions corrigées |
| 3 — Héritage monarchique et révolutionnaire | Cours développé, 22 séquences, chronologie et 12 questions corrigées |
| **4 à 104** | **101 dossiers de synthèse structurés** : 15 chapitres, concepts propres au sujet, cas fictif, débat, méthode et 8 questions corrigées |

**Limite importante :** les 101 dossiers ont un socle pédagogique exploitable, mais ils **n'atteignent pas encore tous** le niveau de densité, les bibliographies spécialisées et la documentation statistique attendus d'un cours expert de 3 500 à 5 000 mots. Les chapitres méthodologiques transversaux réutilisent un cadre commun ; ils ne sont pas 101 monographies intégralement originales. Le site affiche cette différence clairement. Il serait inexact de présenter l'ensemble comme 104 cours universitaires définitivement finalisés.

## Fonctionnalités

- Tableau de bord, catalogue consultable et recherche.
- 104 accès aux séances, organisées en 12 modules.
- Lecteur de cours avec sommaire cliquable, schémas conceptuels et, pour les cours fondateurs, une chronologie ou un simulateur.
- Évaluations corrigées, notes libres et suivi de progression.
- Export/import JSON des progrès et des notes.
- Navigation responsive pour iPhone, tablettes et ordinateurs.

## Organisation technique

Site statique HTML/CSS/JavaScript sans serveur, clé API ou installation de dépendances.

- `index.html` : interface, catalogue, séance 1.
- `course2.js`, `course3.js` : séances 2 et 3.
- `expanded-courses.js` : 101 dossiers thématiques.
- `expanded-courses.css` : mise en forme des dossiers.
- `.github/workflows/pages.yml` : contrôle syntaxique JavaScript et déploiement GitHub Pages.

Dans **Settings → Pages**, conserver **GitHub Actions** comme source. Une mise à jour de la branche `main` déclenche le déploiement automatique.

## Confidentialité

Progression, notes et scores sont conservés dans le navigateur (`localStorage`). Aucune synchronisation multiappareil automatique et aucun compte n'est nécessaire. Pour changer d'appareil, utiliser l'export/import JSON. Ne pas conserver des données sensibles dans les notes d'un appareil partagé.

## Exigences scientifiques et prochaine phase de consolidation

Pour chaque séance, l'objectif final demeure : un texte réellement spécialisé d'environ **3 500 à 5 000 mots**, des graphiques fondés sur des données vérifiées, des sources précises avec auteur/date/périmètre, des controverses académiques étayées, une bibliographie spécifique, des études de cas et une évaluation argumentée.

Les données récentes ne doivent pas être inventées. Les exemples fictifs sont annoncés. Les liens génériques vers des institutions dans les dossiers 4–104 constituent **des pistes de recherche**, et non la preuve chiffrée d'un résultat. Les généralisations concernant les groupes sociaux doivent être contrôlées.

Organismes utiles : [Insee](https://www.insee.fr), [Ined](https://www.ined.fr), [Dares](https://dares.travail-emploi.gouv.fr), [Drees](https://drees.solidarites-sante.gouv.fr), [Crédoc](https://www.credoc.fr), [CEVIPOF](https://www.sciencespo.fr/cevipof/fr/), [Cairn](https://shs.cairn.info).

## Contrôles

Le workflow vérifie la syntaxe des scripts avant publication. Cela ne remplace pas un test complet en navigateur sur les 104 pages et sur iPhone.
