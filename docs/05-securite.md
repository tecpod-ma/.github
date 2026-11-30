# 05 · Sécurité, secrets et accès

[← Sommaire](../README.md#-documentation)

## Règles d'or

1. **Aucun secret dans le code** : mots de passe, clés API, `.env`, dumps de base client. Le `.gitignore` du modèle bloque les cas courants.
2. **2FA obligatoire** pour tous les membres de l'organisation.
3. **Moindre privilège** : accès accordé par équipe, en lecture par défaut.
4. **Jamais de données client réelles** dans les issues, PR, captures ou jeux de tests.

## Secrets dans GitHub Actions

*Settings → Secrets and variables → Actions* du dépôt :

| Type | Usage | Exemple |
|---|---|---|
| **Secret** | Valeur sensible, masquée dans les logs | `SSH_PRIVATE_KEY`, `ODOO_ADMIN_PASSWORD` |
| **Variable** | Configuration non sensible | `PROJECT_URL`, `ODOO_URL` |

Nommage en `MAJUSCULES_AVEC_UNDERSCORES`, préfixé par le service : `CLOUDFLARE_API_TOKEN`, `SSH_HOST`.

## Un secret a fuité ?

1. **Révoquer / régénérer immédiatement** la clé ou le mot de passe à la source. Supprimer le commit ne suffit pas : l'historique et les copies existent.
2. Remplacer la valeur dans les *Secrets* GitHub.
3. Prévenir un admin et noter l'incident.

## Tokens personnels (PAT)

- Préférer les **fine-grained tokens** : un seul dépôt ou un seul usage, droits minimaux, **expiration de 90 jours maximum**.
- Ne jamais coller un token dans une issue, un chat, un e-mail ou un outil tiers.

## Automatisations de sécurité actives

| Outil | Dépôts | Rôle |
|---|---|---|
| Dependabot alerts | tous | Signale les dépendances vulnérables |
| Dependabot security updates | tous | Ouvre automatiquement les PR de correction |
| Secret scanning + push protection | publics | Bloque le push d'un secret connu |
| CodeQL | publics | Analyse statique de sécurité |
| Signalement privé | `.github` | Formulaire *Security → Report a vulnerability* |

Le plan **Team** étend secret scanning et CodeQL aux dépôts privés (via GitHub Advanced Security) et active la protection de branches.

## Signaler une vulnérabilité

Voir [SECURITY.md](../SECURITY.md).
