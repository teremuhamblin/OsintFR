###### **STRUCTURE.md** strictement nécessaire pour la **v1.3 stable** de ton projet `OsintFR`, basé sur le README.md

# 🗂️ OsintFR
- **v1.3 (stable)**

> Vue d'ensemble de l'organisation des fichiers du dépôt. Seuls les éléments essentiels à la version stable sont listés.

```text
OsintFR/
│
├── README.md              # Page principale : présentation, badges, démarrage rapide
├── docs/
│   ├── STRICTURE.md         # Ce fichier : organisation du dépôt
├── LICENCE                # Licence Apache 2.0
│
├── outils/                # Catalogue d'outils OSINT par catégorie
│   ├── reseaux-sociaux.md # Outils d'investigation sur les réseaux sociaux
│   ├── images.md          # Recherche inversée d'images et analyse visuelle
│   ├── domaines.md        # Analyse de domaines, DNS et whois
│   └── geolocalisation.md # Outils de géolocalisation et cartographie
│
├── guides/                # Guides pratiques pour démarrer
│   └── debuter-osint.md   # Guide d'introduction à l'OSINT
│
└── .github/
    └── ISSUE_TEMPLATE/    # Modèles d'issues (suggestion d'outil, correction)
        ├── outil.yml
        └── correction.md
```

## 📌 Règles de la v1.3

- **Un fichier = une catégorie** d'outils, avec table des matières en tête de fichier.
- **Pas de dépendance externe** : le dépôt est purement documentaire (Markdown uniquement).
- **Chaque outil référencé** doit contenir : nom, lien officiel, description courte, niveau (débutant/avancé).
- Les fichiers non listés ci-dessus (brouillons, tests) ne font pas partie de la version stable.
```

### Points clés

- **Strict nécessaire** : 3 fichiers racine (README, STRUCTURE, LICENCE), 5 fichiers de contenu, 2 modèles d'issues — rien de plus pour la v1.3.
- **Cohérent avec le README** : chaque section du README (Fonctionnalités, Démarrage, Contribuer) correspond à un élément réel de la structure.
- **Évolutif** : les catégories d'outils peuvent être enrichies en v1.4 sans casser la structure existante.

Si les noms réels de tes dossiers ou fichiers diffèrent (par exemple un seul fichier `outils.md` au lieu du dossier `outils/`), indique-les-moi et j'ajuste la structure exacte.

