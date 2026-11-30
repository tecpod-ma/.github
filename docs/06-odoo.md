# 06 · Projets Odoo

[← Sommaire](../README.md#-documentation)

## Structure d'un dépôt de modules

```
odoo-<client>/
├── .github/workflows/ci.yml     ← odoo-version: "17.0"
├── requirements.txt             ← dépendances Python externes des modules
├── <client>_base/
│   ├── __init__.py
│   ├── __manifest__.py
│   ├── models/
│   ├── views/
│   ├── security/
│   │   ├── ir.model.access.csv
│   │   └── security.xml
│   ├── data/
│   ├── i18n/fr.po
│   ├── static/description/icon.png
│   └── tests/
│       ├── __init__.py
│       └── test_<sujet>.py
└── <client>_ventes/
```

Un dépôt contient **une version d'Odoo**. Les branches de version (`16.0`, `17.0`) ne sont utilisées que pour les modules réutilisables maintenus sur plusieurs versions.

## Conventions

| Élément | Convention | Exemple |
|---|---|---|
| Nom technique | `snake_case`, préfixe client ou `tecpod_` | `tecpod_paie_maroc` |
| Version du manifest | `<odoo>.<x>.<y>.<z>` | `17.0.1.2.0` |
| Auteur | `TECPOD` | `"author": "TECPOD"` |
| Site | `https://tecpod.ma` | |
| Licence | `LGPL-3` ou `OPL-1` (propriétaire) | |
| Modèles | `<module>.<objet>` | `tecpod.contrat` |
| Vues XML | `<model>_view_<type>` | `tecpod_contrat_view_form` |

## Ce que vérifie la CI

1. **Ruff** : erreurs Python bloquantes (syntaxe, noms non définis).
2. **pylint-odoo** : manifest, traductions, SQL brut, attributs obsolètes…
3. **Installation réelle** de tous les modules dans `odoo:<version>` + PostgreSQL 16, puis **exécution des tests** (`--test-enable`).

Lancer les mêmes contrôles en local :

```bash
pip install pylint-odoo
pylint --load-plugins=pylint_odoo --disable=all --enable=odoolint <module>/
odoo -d test_db -i <module> --test-enable --stop-after-init
```

## Migration de version Odoo

1. Branche `chore/migration-18.0`.
2. Modifier `odoo-version` dans `ci.yml` et la version des manifests.
3. Corriger jusqu'à ce que la CI soit verte, puis tester sur une copie anonymisée de la base.
