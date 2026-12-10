<div align="center">

# OsintFR - v1.3

**Une ressource éducative pour découvrir, pratiquer et vérifier l'OSINT en toute autonomie.**

---

[![Licence Apache 2.0](https://img.shields.io/badge/licence-Apache--2.0-238636?style=for-the-badge)](LICENCE)
[![Langues](https://img.shields.io/badge/langues-FR%20%7C%20EN-1f6feb?style=for-the-badge)](#langues)

---

[![Site web](https://img.shields.io/badge/GitHub_Pages-en_ligne-6f42c1?style=for-the-badge)](https://teremuhamblin.github.io/OsintFR/)
[![Contributions](https://img.shields.io/badge/contributions-bienvenues-6f42c1?style=for-the-badge)](.github/CONTRIBUTING.md)

---

[Parcours](#parcours) · [Ressources](#ressources) · [Communautés](#communautes) · [Formations](#formations) · [Cadre légal](#cadre-légal-et-éthique) · [Contribuer](#contribuer)

</div>

> [!CAUTION]
> OsintFR est réservé à un usage éducatif, éthique et légal. Une donnée publique peut rester personnelle, sensible ou protégée par des conditions d'utilisation. Ne contournez pas un accès, ne harcelez pas une personne, ne collectez pas plus que nécessaire et obtenez une autorisation avant toute vérification ciblée.

## Présentation

OsintFR rassemble des méthodes, outils, bases publiques, supports de formation et communautés utiles pour apprendre à rechercher, recouper et analyser des informations librement accessibles.

Le projet s'adresse principalement aux débutants, aux étudiants et aux analystes qui souhaitent structurer leurs premiers travaux. Il comprend :

- un parcours d'apprentissage progressif ;
- un catalogue de ressources francophones et anglophones ;
- une interface web statique consultable sur GitHub Pages ;
- des recommandations juridiques et éthiques ;
- des espaces de contribution et de maintenance communautaires.

<a id="langues"></a>

## Parcours

```mermaid
flowchart LR
    A[Définir le périmètre] --> B[Collecter]
    B --> C[Vérifier]
    C --> D[Analyser]
    D --> E[Rapporter]
    E -->|Nouveau besoin| A
```

1. **Cadrer** — finalité, périmètre, source, base légale.
2. **Collecter** — privilégier les données publiques et les API officielles.
3. **Vérifier** — recouper au moins deux sources indépendantes.
4. **Analyser** — distinguer les faits, les hypothèses et les incertitudes.
5. **Rapporter** — documenter les sources, dates, méthodes et limites.

## Ressources

### Articles et méthodes

| Thématique | Ressources |
|---|---|
| Méthodologie | [Guide OSINT](https://maynier.eu/blog/2019/01/05/2019-osint-guide/) · [Méthodologie OZINT](https://ozint.eu/fiche-pedagogique/methodologie/) · [Six Pillars of OSINT](https://osintteam.blog/the-six-pillars-of-osint-documentation-59883c8f5927) |
| Géolocalisation | [Géolocaliser une image](https://manufacture-osint.fr/tutoriel-comment-geolocaliser-une-image-avec-losint/) · [Bellingcat](https://www.bellingcat.com/) |
| Accès aux données publiques | [GIJN — France](https://gijn.org/fr/histoires/comment-acceder-a-des-informations-publiques-en-france/) · [Data.gouv.fr](https://www.data.gouv.fr/) |
| Références | [Nothing2hide — Wiki OSINT](https://wiki.nothing2hide.org/doku.php?id=start&do=index) · [OSINT.tools](https://osint.tools/) |

### Outils

> [!WARNING]
> Certains outils peuvent être utilisés à des fins de reconnaissance ou d'énumération. Ils doivent être employés uniquement sur des actifs propres, dans un programme de bug bounty autorisé ou dans tout autre périmètre explicitement approuvé.

| Besoin | Exemples |
|---|---|
| Exploration interactive | [OSINT Framework](https://osintframework.com/) · [Maltego](https://www.maltego.com/) |
| Recherche de pseudo | [Sherlock](https://github.com/sherlock-project/sherlock/) |
| Analyse de domaine | [Recon-ng](https://github.com/lanmaster53/recon-ng) · [theHarvester](https://github.com/laramies/theHarvester) · [BBOT](https://github.com/blacklanternsecurity/bbot) |
| Sous-domaines | [Subfinder](https://github.com/projectdiscovery/subfinder) · [Knockpy](https://github.com/guelfoweb/knock) |
| Images | [TinEye](https://www.tineye.com/) · [ExifTool Online](https://exiftool.pixelpeeper.org/) |
| Archives | [Wayback Machine](https://web.archive.org/) · [Internet Archive](https://archive.org/) |

### Bases publiques

**France**

- [Cadastre.gouv.fr](https://www.cadastre.gouv.fr/) — données cadastrales officielles.
- [Infogreffe](https://www.infogreffe.fr/) — registre du commerce.
- [Sirene](https://www.sirene.fr/) — répertoire officiel des entreprises.
- [Assemblée nationale](https://www2.assemblee-nationale.fr/deputes/recherche) — données publiques sur les députés.

**International**

- [OpenCorporates](https://opencorporates.com/) — open data mondial sur les entreprises.
- [Companies House](https://www.gov.uk/government/organisations/companies-house) — registre britannique.
- [OpenStreetMap](https://www.openstreetmap.org/) — données cartographiques ouvertes.
- [USGS EarthExplorer](https://earthexplorer.usgs.gov/) — archives satellites.

## Communautés

| Communauté | Axe |
|---|---|
| [OSINTFR](https://osintfr.com/) | Communauté francophone, formation et défis |
| [OZINT](https://ozint.eu/) | Ressources, articles et challenges francophones |
| [Reddit r/OSINT](https://www.reddit.com/r/OSINT/) | Discussions internationales |
| [OSINT Foundation](https://www.osintfoundation.com/osint/Standards.asp) | Standards et professionnalisation |
| [Trace Labs](https://www.tracelabs.org/initiatives/search-party) | Challenges OSINT à finalité sociale |

Les statuts d'activité peuvent évoluer. Vérifiez les règles de chaque communauté avant de publier ou de partager des informations.

## Formations

### Gratuit

- [Osint4fun](https://www.osint4fun.eu/challenges/) — challenges progressifs.
- [Security Blue Team — Introduction to OSINT](https://www.securityblue.team/courses/introduction-to-osint).
- [Alison — Fundamentals of OSINT](https://alison.com/course/fundamentals-of-open-source-intelligence-osint).
- [Totem — Social Media Research](https://learn.totem-project.org/courses/course-v1:Totem+TP_SMR_EN+001/about).
- [Trace Labs — OSINT VM](https://www.tracelabs.org/initiatives/osint-vm).

### Payant

- [SANS — Practical OSINT](https://www.sans.org/cyber-security-courses/practical-open-source-intelligence).
- [MOSSE Institute — MOIS](https://www.mosse-institute.com/certifications/mois-certified-osint-expert.html).
- [CSI Linux — Certified OSINT Analyst](https://shop.csilinux.com/shop/uncategorized/csi-linux-certified-osint-analyst/).
- [Oteria](https://www.oteria.fr/) — parcours supérieur en cybersécurité et renseignement.

## Cadre légal et éthique

OsintFR fournit des informations pédagogiques, pas un avis juridique. Pour une mission professionnelle, consultez un juriste ou le DPO de votre organisation.

### Principes

- définir une finalité précise et légitime ;
- collecter uniquement les informations nécessaires ;
- respecter les CGU, `robots.txt`, les API autorisées et les mesures techniques de contrôle d'accès ;
- ne pas usurper une identité, contourner une protection ou accéder frauduleusement à un système ;
- recouper les sources et distinguer faits, hypothèses et opinions ;
- minimiser, sécuriser et supprimer les données personnelles conservées ;
- ne pas publier de données privées, harceler une personne ou pratiquer le doxxing.

### Références

- [RGPD — CNIL](https://www.cnil.fr/fr/reglement-europeen-protection-donnees).
- [Réutilisation de données publiées sur Internet — CNIL](https://www.cnil.fr/fr/recommandations-reutilisateurs-donnees-internet).
- [Code pénal — accès frauduleux à un système](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000030939438/2015-12-19).
- [Code pénal — données personnelles](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006417968/2015-07-01).

## Démarrage

### Consulter le site

Le site statique est disponible à l'adresse suivante : <https://teremuhamblin.github.io/OsintFR/>.

### Utiliser le dépôt localement

```bash
git clone https://github.com/teremuhamblin/OsintFR.git
cd OsintFR
python3 -m http.server 8000 --directory public
```

Ouvrez ensuite <http://localhost:8000>.

Le projet ne nécessite pas de dépendance, de serveur applicatif ni de clé API.

## Organisation

```text
OsintFR/
├── README.md
├── LICENCE
├── docs/
│   ├── README.md
│   └── STRUCTURE.md
├── public/
│   ├── index.html
│   ├── README.md
│   ├── assets/
│   ├── css/
│   ├── js/
│   └── pages/
└── .github/
```

## Contribuer

Les propositions sont les bienvenues. Avant toute contribution :

1. recherchez les doublons ;
2. vérifiez que la ressource répond encore et provient d'une source fiable ;
3. utilisez une description factuelle, concise et sans données personnelles ;
4. indiquez la langue, l'accès et les éventuelles limites d'usage ;
5. créez une branche descriptive et ouvrez une Pull Request.

Exemples de branches :

```text
feat/ressource
fix/lien-mort
docs/guide-de-debutant
site/accessibilite
```

Consultez le guide [CONTRIBUTING.md](.github/CONTRIBUTING.md), les [modèles d'issues](.github/ISSUE_TEMPLATE/) et le [Code de conduite](.github/CODE_OF_CONDUCT.md).

## Licence

Le projet est distribué sous licence [Apache-2.0](LICENCE).

## Auteur

- **TheMadDoG.tmdg** — mainteneur du projet.

Les contributions publiques sont assurées via les issues et les Pull Requests.

---

<div align="center">

**OsintFR** · Open Source · Éducatif · Vérifiable · Responsable

</div>
