# Contribuer à OsintFR

## Avant de commencer

Merci de participer à l'amélioration d'une ressource publique destinée à l'apprentissage. Toute contribution doit respecter le cadre légal, le RGPD, les conditions d'utilisation des sources et le [Code de conduite](CODE_OF_CONDUCT.md).

## Ajouter une ressource

1. Vérifiez qu'elle n'est pas déjà référencée.
2. Ouvrez le lien et confirmez que la page répond.
3. Privilégiez une source officielle, reconnue ou maintenue.
4. Ajoutez une description factuelle sans superlatifs ni données personnelles.
5. Indiquez la langue : français, anglais ou international.
6. Signalez les usages payants ou à double usage.

## Processus recommandé

```bash
git clone https://github.com/teremuhamblin/OsintFR.git
cd OsintFR
git switch -c feat/nom-clair
```

Après modification :

```bash
git add README.md docs public .github
git diff --cached
git commit -m "feat: améliore le catalogue OsintFR"
git push origin feat/nom-clair
```

Ouvrez ensuite une Pull Request contenant :

- le but de la modification ;
- les fichiers concernés ;
- la vérification du lien ou du rendu local ;
- les risques éventuels liés à l'utilisation de la ressource.

## Critères de rejet

Une proposition peut être refusée si elle :

- divulgue des données personnelles ou expose des personnes ;
- facilite l'intrusion ou le contournement d'un accès ;
- repose sur une fuite, un compte compromettant ou une source illégale ;
- contient des liens morts ou ne donne aucune indication de maintenance ;
- duplique une ressource existante sans justification.

## Validation locale

Pour le site :

```bash
python3 -m http.server 8000 --directory public
```

Pour les documents Markdown, vérifiez les titres, les listes, les tables et les liens internes avant de publier.
