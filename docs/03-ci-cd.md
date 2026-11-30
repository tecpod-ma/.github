# 03 · CI/CD et workflows réutilisables

[← Sommaire](../README.md#-documentation)

## Architecture

```
 Dépôt projet (privé)                         tecpod-ma/.github (public)
 ┌────────────────────────────┐               ┌──────────────────────────────┐
 │ ci.yml                     │               │ reusable-node.yml            │
 │  ├ detect (stack)          │──── @v1 ────▶ │ reusable-python.yml          │
 │  ├ node / python / odoo …  │               │ reusable-odoo.yml            │
 │  ├ CI OK                   │               │ reusable-php.yml             │
 │  └ fusion auto Dependabot  │               │ reusable-dotnet.yml          │
 │ pr.yml          ───────────│──── @v1 ────▶ │ reusable-pr-quality.yml      │
 │ release.yml     ───────────│──── @v1 ────▶ │ reusable-release.yml         │
 │ maintenance.yml ───────────│──── @v1 ────▶ │ reusable-maintenance.yml     │
 └────────────────────────────┘               └──────────────────────────────┘
```

Une correction dans `tecpod-ma/.github` s'applique à **tous les projets** dès la publication d'une release `v1.x.y`.

## Détection automatique de la stack (`ci.yml`)

| Stack | Détectée si… | Workflow lancé |
|---|---|---|
| Node.js | `package.json` à la racine | `reusable-node.yml` |
| Odoo | un `__manifest__.py` (3 niveaux max) | `reusable-odoo.yml` |
| Python | `pyproject.toml`, `requirements.txt` ou `setup.py`, et pas d'Odoo | `reusable-python.yml` |
| PHP | `composer.json` ou un fichier `.php` (5 niveaux max) | `reusable-php.yml` |
| .NET | un `.sln` ou `.csproj` (4 niveaux max) | `reusable-dotnet.yml` |

Le job **CI OK** résume le résultat. C'est lui qu'il faudra déclarer comme *status check obligatoire* lors du passage au plan Team.

## Référence des entrées

### reusable-node.yml
| Entrée | Défaut | Description |
|---|---|---|
| `node-version` | `lts/*` | Version de Node.js |
| `working-directory` | `.` | Sous-dossier du projet |

Scripts `package.json` exécutés s'ils existent : `lint`, `typecheck`, `test`, `build`.

### reusable-python.yml
| Entrée | Défaut |
|---|---|
| `python-version` | `3.12` |
| `working-directory` | `.` |

### reusable-odoo.yml
| Entrée | Défaut | Description |
|---|---|---|
| `odoo-version` | `17.0` | Tag de l'image Docker officielle `odoo` |
| `addons-path` | `.` | Dossier contenant les modules |
| `run-tests` | `true` | Installer les modules et lancer leurs tests |

### reusable-php.yml
| Entrée | Défaut |
|---|---|
| `php-version` | `8.3` |
| `working-directory` | `.` |

### reusable-dotnet.yml
| Entrée | Défaut |
|---|---|
| `dotnet-version` | `8.0.x` |
| `working-directory` | `.` |

## Monorepo / plusieurs applications

Remplacer la détection automatique par des appels explicites :

```yaml
jobs:
  api:
    uses: tecpod-ma/.github/.github/workflows/reusable-python.yml@v1
    with: { working-directory: backend }
  front:
    uses: tecpod-ma/.github/.github/workflows/reusable-node.yml@v1
    with: { working-directory: frontend, node-version: "22" }
```

## Versions des workflows partagés

| Référence | Comportement | Usage |
|---|---|---|
| `@v1` | Dernière version 1.x (corrections et ajouts compatibles) | **Recommandé** |
| `@v1.2.0` | Version figée | Projet sensible, en gel |
| `@main` | Dernier commit, non publié | Tests uniquement |
