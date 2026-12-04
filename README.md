<div align="center">

<picture>
  <img src="picture/OSINT-HUB-FR.jpg" alt="Bannière OSINT-HUB-FR" width="754">
</picture>

# 🕵️‍♂️ O

**Apprendre l'OSINT : outils, méthodes et guides.**

[![License](https://img.shields.io/badge/licence-Apache--2.0-blue?style=for-the-badge)](LICENCE)
[![Langue](https://img.shields.io/badge/langue-FR%20%7C%20EN-informational?style=for-the-badge)](#-présentation)
[![Contributions](https://img.shields.io/badge/PR-bienvenues-brightgreen?style=for-the-badge)](#-contribuer)
[![Dernière MAJ](https://img.shields.io/github/last-commit/Anadema/OSINT-HUB-FR?style=for-the-badge)](https://github.com/Anadema/OSINT-HUB-FR/commits/main)
[![Stars](https://img.shields.io/github/stars/Anadema/OSINT-HUB-FR?style=for-the-badge)](https://github.com/Anadema/OSINT-HUB-FR/stargazers)
[![Awesome](https://img.shields.io/badge/awesome-list-fc60a8?style=for-the-badge)](https://github.com/sindresorhus/awesome)

[🚀 Démarrer](#-parcours-débutant) · [🧠 Ressources](#-ressources) · [👥 Communautés](#-communautés) · [🎓 Formations](#-formations) · [💼 Métiers](#-métiers--emploi) · [⚖️ Cadre légal](#️-éthique-légalité-et-rgpd)

</div>

---

## 📌 Présentation

🇫🇷 **OsintFR** est une ressource pensée pour les **étudiants** et les **débutants**.
Elle rassemble *outils, méthodes et guides pas à pas, en français et parfois en anglais, pour apprendre à collecter, analyser et vérifier des informations publiques de manière* **éthique, progressive et pédagogique**.

🇬🇧 **OsintFR** is a curated resource for **students** and **beginners**: tools, methods and step-by-step guides (mostly French, some English) *to collect, analyze and verify publicly available information* **ethically and progressively**.

> [!IMPORTANT]
- Ce dépôt est **éducatif**. Respectez la loi (*RGPD, droit pénal, CGU des plateformes*).
- Voir [Éthique & légalité](#-éthique-légalité-et-rgpd).

---

## 🧭 Sommaire

<details open>
<summary><strong>Afficher / masquer</strong></summary>

1. [🚀 Parcours débutant](#-parcours-débutant)
2. [🧠 Ressources](#-ressources)
   - [✍️ Articles](#-articles) · [🧭 Méthodes](#-méthodes) · [📚 Livres](#-livres-en) · [🖼️ Slides FR/EN](#-slides-pdf)
   - [🎥 Vidéos](#-vidéos--podcasts) · [🙏 Cheat-sheets](#-cheat-sheets) · [🔧 Outils](#-outils) · [🗄️ Bases publiques](#-bases-de-données-publiques)
   - [🛰️ GEOINT](#-geoint) · [🧰 Boards](#-boards) · [🧩 Plateformes](#-plateformes) · [🔐 Privacy & OPSEC](#-privacy--opsec)
3. [👥 Communautés](#-communautés)
4. [🎓 Formations](#-formations)
5. [🕹️ Challenges](#-challenges--ctf)
6. [💼 Métiers & emploi](#-métiers--emploi)
7. [⚖️ Éthique, légalité et RGPD](#-éthique-légalité-et-rgpd)
8. [🤝 Contribuer](#-contribuer) · [📜 Licence](#-licence) · [👤 Auteurs](#-auteurs)

</details>

---

## 🚀 Parcours débutant

```mermaid
flowchart LR
    A[📖 Comprendre<br/>cadre légal + bases] --> B[🧭 Méthode<br/>cycle du renseignement]
    B --> C[🔧 Outils<br/>moteurs, réseaux, géo]
    C --> D[🕹️ Pratique<br/>challenges & CTF]
    D --> E[🎓 Certifier<br/>formations]
    E --> F[💼 Métier<br/>analyste OSINT]
    style A fill:#1f6feb,color:#fff
    style F fill:#238636,color:#fff
```

### Cycle d'une investigation

```mermaid
flowchart TD
    P[1. Planifier<br/>objectif + périmètre légal] --> C[2. Collecter<br/>sources ouvertes]
    C --> V[3. Vérifier<br/>recoupement ≥ 2 sources]
    V --> A[4. Analyser<br/>chronologie, liens, géoloc]
    A --> R[5. Rapporter<br/>faits vs hypothèses]
    R -->|nouveaux besoins| P
```

### Répartition des ressources

```mermaid
pie showData title Ressources du dépôt (à ajuster)
    "Outils" : 60
    "Articles & méthodes" : 28
    "Communautés" : 16
    "Formations & challenges" : 26
    "Entreprises & emploi" : 30
```

---

## 🧠 Ressources

**Légende :** 🟢 actif · 🟠 peu actif · 🔴 à vérifier · 🆓 gratuit · 💶 payant · 🇫🇷 français · 🇬🇧 anglais

### ✍️ Articles

| Ressource | Description | Langue |
|---|---|:---:|
| [Fiche métier OSINT Analyst](https://guardia.school/metiers/osint-analyst.html) | Missions, compétences, débouchés en France | 🇫🇷 |
| [OSINT Investigator Career](https://www.wgu.edu/career-guide/information-technology/osint-career.html) | Guide carrière anglophone | 🇬🇧 |
| [Nothing2hide – Wiki OSINT](https://wiki.nothing2hide.org/doku.php?id=start&do=index) | Wiki encyclopédique | 🇫🇷 |
| [Bellingcat](https://www.bellingcat.com/) | Études de cas GEOINT, analyse satellite | 🇬🇧 |
| [GIJN (FR)](https://gijn.org/fr/) | Journalisme d'investigation | 🇫🇷 |
| [Manufacture OSINT – Blog](https://manufacture-osint.fr/posts/) | Tutoriels, géolocalisation | 🇫🇷 |

<details>
<summary>📂 Voir les autres articles</summary>

(Reprenez ici vos liens restants : The Six Pillars of OSINT, Dutchosintguy, Verisources x3, Maltego tuto, OSINT Curious, WebBreacher, etc.)

</details>

### 🧭 Méthodes

| Ressource | Sujet |
|---|---|
| [Cadre légal de l'OSINT](https://www.village-justice.com/articles/quel-est-cadre-legal-osint,49186.html) | Droit français |
| [Cadre normatif et résistance au changement (2025)](https://www.lexing.law/wp-content/uploads/2025/09/OSINT-cadre-normatif-resistance-changement-Raphael-Liotier-2025.pdf) | Normes et pratiques |
| [Méthodologie OZINT](https://ozint.eu/fiche-pedagogique/methodologie/) | Étapes d'une enquête |
| [Maltego – 12 étapes](https://static.maltego.com/cdn/Infographics/12-OSINT-Steps-to-Gather-Online-Evidence.pdf) | Collecte de preuves numériques |

### 🔧 Outils

> [!WARNING]
> Certains outils (fuites de données, énumération DNS, recherche d'identifiants) sont à **double usage**. Utilisez-les uniquement dans un cadre légal et autorisé.

| Outil | Catégorie | Licence / accès |
|---|---|:---:|
| [Sherlock](https://github.com/sherlock-project/sherlock) | Recherche de pseudos | 🆓 OSS |
| [SpiderFoot](https://github.com/smicallef/spiderfoot) | Reconnaissance automatisée | 🆓 OSS |
| [theHarvester](https://github.com/laramies/theHarvester) | Emails, sous-domaines, IP | 🆓 OSS |
| [Recon-ng](https://github.com/lanmaster53/recon-ng) | Framework de reconnaissance | 🆓 OSS |
| [Holehe](https://github.com/megadose/holehe) | Email → comptes associés | 🆓 OSS |
| [Subfinder](https://github.com/projectdiscovery/subfinder) | Sous-domaines | 🆓 OSS |
| [Maltego](https://www.maltego.com/) | Graphes de relations | 💶 / CE |
| [OSINT Framework](https://osintframework.com/) | Annuaire interactif | 🆓 |

(Dédoublonnez ensuite le reste de votre liste « Tools ».)

*Les sections Bases publiques, GEOINT, Boards, Plateformes, Privacy & OPSEC, Communautés, Formations, Challenges et Jobs suivent le même modèle de tableau. Pour les communautés et les challenges, ajoutez une colonne « Statut » avec 🟢, 🟠 ou 🔴, et une colonne « Vérifié le ».*

---

## ⚖️ Éthique, légalité et RGPD

```mermaid
flowchart TD
    Q{Donnée publique ?} -->|Non| X[⛔ Stop]
    Q -->|Oui| F{Finalité légitime<br/>et proportionnée ?}
    F -->|Non| X
    F -->|Oui| P{Données personnelles ?}
    P -->|Oui| R[RGPD : minimisation,<br/>base légale, durée limitée]
    P -->|Non| OK[✅ Poursuivre]
    R --> OK
```

- Ne jamais contourner une authentification ni accéder à un système sans autorisation.
- Documenter ses sources, ses dates de collecte et ses méthodes.
- Protéger sa propre exposition : compte dédié, VM isolée, séparation des identités.

---

## 🤝 Contribuer
```text
1. Forkez le dépôt et créez une branche `feat/nom-ressource`.
2. Ajoutez le lien dans la bonne section, sans doublon, avec description, langue et statut.
3. Vérifiez que le lien répond et que la source est officielle ou reconnue.
4. Ouvrez une Pull Request. Un `CONTRIBUTING.md` et un `SECURITY.md` sont recommandés.
```

## 📜 Licence

Publié sous [Apache-2.0](https://github.com/teremuhamblin/OsintFR/blob/main/LICENCE).

## ⚠️ Avertissement / Disclaimer

🇫🇷 *Support informatif à visée éducative uniquement. Les auteurs déclinent toute responsabilité en cas d'usage détourné ou malveillant. Chaque utilisateur est seul responsable de ses actes*.

🇬🇧 *Informational resource for educational purposes only. The authors are not liable for any misuse*.

## 👤 Auteurs

**TheMadDoG.tmdg**

<div align="center"><sub>⭐ ***Si ce dépôt vous aide, laissez une étoile***.</sub></div>
