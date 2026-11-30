# 08 · Administration de l'organisation

[← Sommaire](../README.md#-documentation)

## Équipes et droits

| Équipe | Droits sur les dépôts | Membres |
|---|---|---|
| `admins` | Admin | Direction technique |
| `developpeurs` | Écriture (push, PR) | Développeurs |

Droit par défaut des membres : **lecture**. Les accès supplémentaires passent par les équipes, jamais par des droits individuels.

### Arrivée d'un collaborateur
1. Vérifier que sa **2FA** est activée.
2. *People → Invite member*, puis l'ajouter à l'équipe adaptée.
3. Lui transmettre [02-workflow-git](02-workflow-git.md) et [05-securite](05-securite.md).

### Départ d'un collaborateur
1. Le retirer de l'organisation (*People → Remove*). Ses accès sont coupés immédiatement.
2. Faire tourner les secrets auxquels il avait accès (serveurs, API).
3. Réassigner ses issues et PR ouvertes.

## Paramètres appliqués

| Paramètre | Valeur |
|---|---|
| Droit par défaut des membres | Lecture |
| Fork des dépôts privés | Interdit |
| Fusion des PR | Squash uniquement, branche supprimée après fusion |
| Workflows Actions | Lecture seule par défaut, création de PR autorisée |
| Dependabot (nouveaux dépôts) | Alertes + correctifs de sécurité activés |
| Branche `main` de `.github` | Protégée : PR + 1 approbation, contournement admins |

## Labels

Source unique : [`labels.yml`](../labels.yml). Pour ajouter un label, modifier ce fichier par PR.
Il est synchronisé chaque lundi dans tous les dépôts. Les labels hors liste ne sont pas supprimés.

## Tableau de bord

[TECPOD Roadmap](https://github.com/orgs/tecpod-ma/projects/1) : champs Statut, Priorité, Taille, Date de début, Échéance.
Activer *Workflows → Auto-add to project* pour y ajouter automatiquement les nouvelles issues.

## Passage au plan Team : à configurer

- [ ] Ruleset d'organisation sur `main` de tous les dépôts : PR obligatoire, 1 approbation, status check **CI OK**
- [ ] Interdire la création de dépôts publics par les membres
- [ ] Secret scanning et CodeQL sur les dépôts privés (Advanced Security)
- [ ] Environnements `staging` / `production` avec approbation avant déploiement
