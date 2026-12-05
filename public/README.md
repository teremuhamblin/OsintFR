# 🌐 Site web – OsintFR

Ce dossier contient le site statique du projet **OsintFR** : page d'accueil `public/index.html`, pages HTML associées et ressources.

## Structure

```text
public/
├── index.html      # Page d'accueil
├── pages/          # Pages HTML complémentaires
├── css/            # Feuilles de style
├── js/             # Scripts
├── assets/         # Images, icônes, polices
└── README.md
```

## Utilisation locale

```bash
cd public
python3 -m http.server 8000
```

Ouvrez ensuite <http://localhost:8000> dans votre navigateur.

## Conventions

- HTML5 sémantique, encodage UTF-8.
- Noms de fichiers en minuscules, sans espaces.
- Aucune donnée personnelle ni clé d'API dans le code.
- Liens externes vérifiés avant publication.

## Déploiement

Le dossier `public/` est la racine publiable du site. Il peut être servi tel quel par GitHub Pages, Netlify, Cloudflare Pages ou un serveur web statique.

## Évolutions prévues

- Pages thématiques (ressources, outils, communautés).
- Version anglaise du site.

## Licence

Voir la [`LICENCE`](../LICENCE) à la racine du dépôt.

---

[⬆️ Retour au dépôt](../README.md)
