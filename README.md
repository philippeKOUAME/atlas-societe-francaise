# ATLAS — Comprendre la société française

Plateforme personnelle de formation de niveau expert consacrée à l'étude de la société française.

**Site prévu :** https://philippekouame.github.io/atlas-societe-francaise/

## État pédagogique

- 12 modules, 104 séances référencées.
- La séance 1, « Anatomie générale de la société française », est disponible sous forme d'une adaptation structurée et illustrée. Elle ne constitue pas encore une reproduction intégrale du texte approfondi d'origine.
- Les séances 2 à 104 sont annoncées dans le catalogue et **restent à rédiger**.
- Quiz et corrigés, étude de cas, simulateur d'unités de consommation, ressources documentaires, notes et suivi de progression.
- Les exemples chiffrés fictifs sont identifiés comme tels. Vérifier dans les publications officielles toute donnée récente avant de la diffuser.

## Publication GitHub Pages

Un workflow est fourni dans `.github/workflows/pages.yml`. Dans le dépôt : **Settings → Pages → Build and deployment → Source = GitHub Actions**. Si GitHub réclame une autorisation, l'accorder dans les paramètres du dépôt. Puis ouvrir **Actions**, sélectionner « Déployer ATLAS sur GitHub Pages » et lancer **Run workflow** si nécessaire. Après succès, le site s'ouvre à l'adresse ci-dessus. Chaque mise à jour de la branche `main` relance un déploiement.

## Architecture

La version publiée est autonome : `index.html` contient son HTML, son CSS et son JavaScript. Le site ne nécessite ni serveur applicatif, ni installation npm, ni clé API.

## Données privées

Les notes, scores et séances terminées sont conservés dans le navigateur (stockage local). Ils ne sont jamais publiés sur GitHub. L'export/import JSON depuis la page « Mes notes » permet de transférer sa progression ; l'effacement des données du navigateur peut supprimer une progression non exportée.

## Maintenance et pédagogie

La source pédagogique intégrée au fichier `index.html` peut être enrichie. Préserver l'exhaustivité, les références bibliographiques et les visuels de chaque séance. Avant toute publication, vérifier les sources, les chiffres datés et le fonctionnement sur ordinateur et iPhone.

## Licence

Usage personnel pour cette plateforme ; les travaux et contenus tiers cités conservent leurs droits respectifs.
