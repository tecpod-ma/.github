<div align="center">

# ⚙️ tecpod-ma/.github

**Configuration commune de l'organisation TECPOD**

Modèles, workflows réutilisables, conventions et documentation partagés par tous les dépôts.

[![Validation](https://github.com/tecpod-ma/.github/actions/workflows/validate.yml/badge.svg)](https://github.com/tecpod-ma/.github/actions/workflows/validate.yml)
[![Release](https://img.shields.io/github/v/release/tecpod-ma/.github?label=version)](https://github.com/tecpod-ma/.github/releases)

</div>

---

## 📑 Sommaire

- [Contenu du dépôt](#-contenu-du-dépôt)
- [Workflows réutilisables](#-workflows-réutilisables)
- [Documentation](#-documentation)
- [Modifier ce dépôt](#-modifier-ce-dépôt)

## 📂 Contenu du dépôt

```
.github/
├── .github/
│   ├── workflows/
│   │   ├── reusable-*.yml        ← workflows partagés, appelés par les autres dépôts
│   │   ├── validate.yml          ← contrôle de ce dépôt (actionlint, YAML, liens)
│   │   └── release.yml           ← versions et tag majeur v1
│   ├── CODEOWNERS
│   └── dependabot.yml
├── ISSUE_TEMPLATE/               ← formulaires d'issues (appliqués à tous les dépôts)
├── PULL_REQUEST_TEMPLATE.md      ← modèle de PR (appliqué à tous les dépôts)
├── workflow-templates/           ← workflows proposés dans « Actions → New workflow »
├── profile/README.md             ← page d'accueil publique de l'organisation
├── docs/                         ← guides internes (voir ci-dessous)
├── labels.yml                    ← labels communs, synchronisés chaque semaine
├── CONTRIBUTING.md · SECURITY.md · SUPPORT.md · CODE_OF_CONDUCT.md
└── README.md
```

> **Pourquoi ce dépôt est public ?** GitHub n'applique les fichiers communs (modèles, CONTRIBUTING, SECURITY…)
> et la page de profil qu'à partir d'un dépôt `.github` **public**. Il ne contient ni code client ni secret.

## 🔁 Workflows réutilisables

Appelés depuis n'importe quel dépôt de l'organisation, en **version figée** `@v1` :

| Workflow | Usage | Entrées principales |
|---|---|---|
| [`reusable-node.yml`](.github/workflows/reusable-node.yml) | Lint, typecheck, tests, build (npm / pnpm / yarn) | `node-version`, `working-directory` |
| [`reusable-python.yml`](.github/workflows/reusable-python.yml) | Ruff + pytest | `python-version`, `working-directory` |
| [`reusable-odoo.yml`](.github/workflows/reusable-odoo.yml) | pylint-odoo + installation et tests des modules dans Odoo + PostgreSQL | `odoo-version`, `addons-path`, `run-tests` |
| [`reusable-php.yml`](.github/workflows/reusable-php.yml) | Syntaxe PHP, Composer, PHPStan, PHPUnit | `php-version`, `working-directory` |
| [`reusable-dotnet.yml`](.github/workflows/reusable-dotnet.yml) | restore, format, build, test | `dotnet-version`, `working-directory` |
| [`reusable-pr-quality.yml`](.github/workflows/reusable-pr-quality.yml) | Titre Conventional Commits, labels auto, taille, assignation | — |
| [`reusable-release.yml`](.github/workflows/reusable-release.yml) | Version, CHANGELOG et release GitHub (release-please) | — |
| [`reusable-maintenance.yml`](.github/workflows/reusable-maintenance.yml) | Synchronisation des labels, issues/PR inactives | — |

```yaml
jobs:
  ci:
    uses: tecpod-ma/.github/.github/workflows/reusable-node.yml@v1
    with:
      node-version: "22"
```

Référence complète : [docs/03-ci-cd.md](docs/03-ci-cd.md).

## 📚 Documentation

| # | Guide | Pour qui |
|---|---|---|
| 01 | [Démarrer un nouveau projet](docs/01-nouveau-projet.md) | Chef de projet, développeur |
| 02 | [Workflow Git : branches, commits, PR, revue](docs/02-workflow-git.md) | Tous les développeurs |
| 03 | [CI/CD et workflows réutilisables](docs/03-ci-cd.md) | Développeurs, DevOps |
| 04 | [Versions et releases](docs/04-releases.md) | Développeurs, chef de projet |
| 05 | [Sécurité, secrets et accès](docs/05-securite.md) | Tous |
| 06 | [Projets Odoo](docs/06-odoo.md) | Équipe Odoo |
| 07 | [Site WordPress](docs/07-wordpress.md) | Équipe web |
| 08 | [Administration de l'organisation](docs/08-administration.md) | Admins |

## 🛠 Modifier ce dépôt

1. Créer une branche `feat/…`, `fix/…` ou `docs/…`, puis ouvrir une Pull Request (la branche `main` est protégée).
2. Le workflow **Validation** vérifie les workflows (actionlint), les fichiers YAML et les liens Markdown.
3. À la fusion, *release-please* prépare la version suivante. Publier la release déplace le tag `v1`
   **et tous les dépôts reçoivent la mise à jour**. Un changement cassant (`feat!:`) crée `v2` sans impacter les dépôts restés en `v1`.
