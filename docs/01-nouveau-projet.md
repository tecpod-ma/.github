# 01 · Démarrer un nouveau projet

[← Sommaire](../README.md#-documentation)

## 1. Créer le dépôt

1. Ouvrir [project-template](https://github.com/tecpod-ma/project-template) → **Use this template → Create a new repository**.
2. Propriétaire : `tecpod-ma`. Visibilité : **Private** (sauf projet open source validé).
3. Nommage, en minuscules avec tirets :

| Type de projet | Format | Exemple |
|---|---|---|
| Projet client | `<client>-<projet>` | `alpha-portail-rh` |
| Modules Odoo client | `odoo-<client>` | `odoo-alpha` |
| Module Odoo réutilisable | `odoo-addon-<nom>` | `odoo-addon-paie-maroc` |
| Site web | `<domaine>` | `tecpod.ma` |
| Outil interne | `tool-<nom>` | `tool-facturation` |
| Bibliothèque / package | `lib-<nom>` | `lib-api-client` |

4. Renseigner la **description**, les **topics** (`client-alpha`, `odoo`, `wordpress`…) et l'équipe dans *Settings → Collaborators and teams*.

## 2. Checklist après création

- [ ] Remplir le `README.md` : objectif, installation, lancement, déploiement
- [ ] `.github/dependabot.yml` : décommenter les écosystèmes utilisés (npm, pip, composer, nuget, docker)
- [ ] Projet Odoo : ajuster `odoo-version` dans `.github/workflows/ci.yml`
- [ ] `release-please-config.json` : choisir le `release-type` (`node`, `python`, `php`, `simple`…)
- [ ] `.github/CODEOWNERS` : désigner les relecteurs (équipe ou personnes)
- [ ] Ajouter les secrets de déploiement dans *Settings → Secrets and variables → Actions*
- [ ] Lier le dépôt au tableau [TECPOD Roadmap](https://github.com/orgs/tecpod-ma/projects/1)
- [ ] Premier commit `feat: initialisation du projet` → vérifier que la CI est verte

## 3. Ce qui fonctionne automatiquement

Dès la création, sans configuration :

| Automatisation | Détail |
|---|---|
| CI | Détection de la stack, lint, tests, build ([03-ci-cd](03-ci-cd.md)) |
| Contrôle des PR | Titre conventionnel, labels de langage et de taille, assignation de l'auteur |
| Releases | PR de release, CHANGELOG, tags ([04-releases](04-releases.md)) |
| Dépendances | PR Dependabot hebdomadaires, fusion auto des patch/minor si CI verte |
| Maintenance | Labels synchronisés, issues inactives fermées après 59 jours |
