# 04 · Versions et releases

[← Sommaire](../README.md#-documentation)

Les versions suivent [SemVer](https://semver.org/lang/fr/) : `MAJEURE.MINEURE.PATCH`.
Elles sont **calculées automatiquement** à partir des commits par [release-please](https://github.com/googleapis/release-please).

## Cycle

```
 feat: … ─┐
 fix:  … ─┼──▶ fusion sur main ──▶ PR « chore(main): release 1.4.0 » (tenue à jour automatiquement)
 fix:  … ─┘                                   │
                                              ▼  fusionner quand on veut livrer
                               tag v1.4.0 + release GitHub + CHANGELOG.md
                                              │
                                              ▼  (optionnel) job de déploiement
```

1. Chaque fusion `feat`/`fix` sur `main` met à jour la **PR de release**.
2. **Fusionner la PR de release = livrer.** Le tag, la release GitHub et le `CHANGELOG.md` sont créés.
3. Les commits `chore`, `docs`, `ci`… n'entraînent pas de release.

## Déployer à la release

Dans `.github/workflows/release.yml` du projet :

```yaml
  deploy:
    needs: release
    if: needs.release.outputs.release_created == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: ./deploy.sh ${{ needs.release.outputs.tag_name }}
```

## Bon à savoir

- Sur la PR de release, GitHub peut demander **« Approve and run workflows »**, car elle est créée par le bot `github-actions`. Cliquer pour lancer la CI.
- Forcer une version : commit vide `git commit --allow-empty -m "chore: release 2.0.0" -m "Release-As: 2.0.0"`.
- Corriger une note de version : modifier le texte de la release GitHub après publication.
