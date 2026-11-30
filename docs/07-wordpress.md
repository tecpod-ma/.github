# 07 · Site WordPress

[← Sommaire](../README.md#-documentation)

Dépôt : [tecpod-ma/tecpod.ma](https://github.com/tecpod-ma/tecpod.ma)

## Ce qui est versionné

| Versionné ✅ | Non versionné ❌ (reste sur le serveur) |
|---|---|
| `wp-content/themes/tecpod/` (thème sur mesure) | Cœur WordPress |
| `wp-content/plugins/<plugin-tecpod>/` | Plugins du marché (installés depuis l'admin) |
| `wp-content/mu-plugins/` | `wp-content/uploads/` (médias) |
| | `wp-config.php` (identifiants) |

## Déploiement

`push` sur `main` touchant `wp-content/` → vérification syntaxe PHP → **rsync SSH** des seuls dossiers versionnés → purge du cache Cloudflare.

Secrets à définir dans le dépôt : `SSH_HOST`, `SSH_USER`, `SSH_PRIVATE_KEY`, `WP_PATH`, et en option `SSH_PORT`, `CLOUDFLARE_ZONE_ID`, `CLOUDFLARE_API_TOKEN`.

Générer une clé dédiée au déploiement :

```bash
ssh-keygen -t ed25519 -C "github-deploy-tecpod.ma" -f deploy_key -N ""
# deploy_key.pub → ~/.ssh/authorized_keys sur le serveur
# deploy_key     → secret SSH_PRIVATE_KEY
```

## Bonnes pratiques

- Toujours tester en local (LocalWP, Docker…) avant de fusionner.
- Mettre à jour les plugins du marché depuis l'admin, **après une sauvegarde**.
- Aucun mot de passe ou clé API dans le thème : utiliser `wp-config.php` ou des constantes d'environnement.
