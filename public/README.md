# Documentation du site OsintFR

Le dossier `public/` contient le site statique publié par GitHub Pages.

## Utilisation locale

Depuis la racine du dépôt :

```bash
python3 -m http.server 8000 --directory public
```

Puis ouvrir <http://localhost:8000>.

## Structure

- `index.html` : page principale, styles et scripts intégrés ;
- `pages/` : pages HTML complémentaires à venir ;
- `css/` : feuilles de style externes lorsque elles seront séparées ;
- `js/` : scripts externes lorsque ils seront séparés ;
- `assets/` : images, icônes et autres médias.

## Compatibilité

Le site est conçu comme une application statique sans dépendance de build. Toute fonctionnalité doit rester utilisable sans JavaScript pour le contenu essentiel. Les scripts optionnels ne doivent jamais transmettre de données personnelles à un service tiers.

## Déploiement

GitHub Pages doit publier la racine `public/` ou être configuré pour utiliser le dossier correspondant. Le site peut également être servi par Netlify, Cloudflare Pages ou tout serveur HTTP statique.

## Sécurité et confidentialité

- aucune clé API ni secret ne doit être placé dans ce dossier ;
- aucune donnée personnelle ne doit être ajoutée aux scripts ou à l'historique du navigateur ;
- les liens externes doivent utiliser `noopener noreferrer` lorsqu'ils ouvrent un nouvel onglet ;
- les mises à jour doivent maintenir les règles CSP existantes sans affaiblir inutilement la protection.

## Licence

Le site suit la licence Apache-2.0 du dépôt.
