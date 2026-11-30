# Contribuer chez TECPOD

## Flux de travail

1. Créer une issue (bug, fonctionnalité ou tâche) via les modèles proposés.
2. Créer une branche depuis `main` : `feat/<n°issue>-description`, `fix/<n°issue>-description`, `chore/...`.
3. Committer au format **Conventional Commits** :
   - `feat: ajout export PDF des factures` → nouvelle version mineure
   - `fix: correction calcul TVA` → nouvelle version patch
   - `feat!: ...` ou `BREAKING CHANGE:` → nouvelle version majeure
   - `chore:`, `docs:`, `refactor:`, `test:`, `ci:`, `perf:`, `style:` → pas de release
4. Ouvrir une Pull Request (le titre doit lui aussi suivre Conventional Commits), lier l'issue avec `Closes #123`.
5. La CI doit être verte et au moins une relecture approuvée avant fusion (**squash merge**).

## Releases

Les releases sont automatiques : à chaque fusion sur `main`, *release-please* tient à jour une PR « chore(main): release x.y.z ».
Fusionner cette PR crée le tag, la release GitHub et met à jour `CHANGELOG.md`.

## Qualité

- Respecter `.editorconfig` et les linters du projet.
- Ajouter des tests pour toute correction ou fonctionnalité.
- Ne jamais committer de secrets (`.env`, clés, mots de passe) : utiliser les *GitHub Secrets*.
