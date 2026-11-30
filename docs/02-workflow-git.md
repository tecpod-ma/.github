# 02 · Workflow Git

[← Sommaire](../README.md#-documentation)

## Branches

```
main  ──●─────────●──────────●──────▶  production, toujours déployable
         \       /          /
          ●─●─●─●  feat/42-export-pdf
                   \       /
                    ●─●─●  fix/57-calcul-tva
```

| Préfixe | Usage | Exemple |
|---|---|---|
| `feat/` | Nouvelle fonctionnalité | `feat/42-export-pdf` |
| `fix/` | Correction de bug | `fix/57-calcul-tva` |
| `hotfix/` | Correction urgente en production | `hotfix/63-paiement-bloque` |
| `chore/` | Maintenance, outillage, dépendances | `chore/maj-odoo-17` |
| `docs/` | Documentation seule | `docs/guide-installation` |
| `refactor/` | Refonte sans changement fonctionnel | `refactor/service-facture` |

Règles : toujours partir de `main` à jour, inclure le **numéro d'issue**, branches courtes (quelques jours maximum).

## Messages de commit : Conventional Commits

```
<type>(<portée optionnelle>): <description à l'impératif, en minuscules>

[corps optionnel : le pourquoi]

[pied optionnel : Closes #42, BREAKING CHANGE: …]
```

| Type | Effet sur la version | Exemple |
|---|---|---|
| `feat` | **mineure** 1.2.0 → 1.3.0 | `feat(facture): ajout export PDF` |
| `fix` | **patch** 1.2.0 → 1.2.1 | `fix(tva): arrondi à 2 décimales` |
| `feat!` / `BREAKING CHANGE:` | **majeure** 1.2.0 → 2.0.0 | `feat!: nouvelle API d'authentification` |
| `perf` | patch | `perf: index sur res_partner.ref` |
| `docs`, `chore`, `refactor`, `test`, `ci`, `build`, `style` | aucune release | `chore: mise à jour eslint` |

## Pull Requests

1. Titre **au format Conventional Commits** : c'est lui qui devient le commit final (squash).
2. Description via le modèle, avec `Closes #<issue>`.
3. PR petite et ciblée, idéalement moins de 400 lignes. Le label `size/*` est ajouté automatiquement.
4. **CI verte obligatoire** et **au moins une approbation**.
5. Fusion : **Squash and merge** uniquement. La branche est supprimée automatiquement.

## Revue de code

- Répondre aux revues sous 24 h ouvrées.
- Préfixer les commentaires : `bloquant:`, `suggestion:`, `question:`, `nit:` (détail).
- Vérifier : logique métier, sécurité (droits, injections, secrets), tests, lisibilité, performances.
- L'auteur résout les conversations. Le relecteur approuve quand tout est réglé.

## Issues

| Formulaire | Label | Titre |
|---|---|---|
| 🐛 Bug | `type: bug` | `fix: …` |
| ✨ Fonctionnalité | `type: feature` | `feat: …` |
| 🧹 Tâche | `type: chore` | `chore: …` |

Ajouter une **priorité** (`priority: *`) au tri. Le cycle `status: *` suit l'avancement sur le tableau de bord.
