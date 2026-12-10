# Structure du projet OsintFR

## Organisation maintenue

```text
OsintFR/
├── README.md                 Présentation générale et catalogue
├── LICENCE                   Licence Apache 2.0
├── docs/
│   ├── README.md             Index de la documentation
│   ├── STRUCTURE.md          Organisation du dépôt
│   └── LICENSE.docs          Note historique de licence
├── public/
│   ├── index.html            Application web statique
│   ├── README.md             Documentation du site
│   ├── assets/               Médias du site
│   ├── css/                  Feuilles de style
│   ├── js/                   Scripts clients
│   └── pages/                Pages secondaires prévues
└── .github/
    ├── CODE_OF_CONDUCT.md
    ├── CONTRIBUTING.md
    ├── SECURITY.md
    ├── SUPPORT.md
    ├── ISSUE_TEMPLATE/
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
```

## Conventions

- utiliser des noms de fichiers en minuscules et sans espaces lorsque cela est possible ;
- maintenir des liens relatifs entre les documents locaux ;
- ne conserver aucune clé, secret ou donnée personnelle dans `public/` ;
- documenter tout changement fonctionnel dans le README concerné ;
- vérifier les liens externes avant une validation en production ;
- laisser à GitHub Pages uniquement les fichiers nécessaires à la publication statique.

## Gouvernance des fichiers

- `README.md` : description publique du projet et liste éditoriale des ressources.
- `public/index.html` : interface principale du site.
- `.github/` : processus communautaires, automatisation et modèles.
- `docs/` : documentation technique du dépôt.
- `LICENCE` : licence applicable à l'ensemble du projet.
