# LanguageStudy

[English](README.md) | [Português](README.pt.md) | [Deutsch](README.de.md) | **Français**

Plateforme personnelle d'étude pour l'**allemand** (Pré-A1 à C2 + IT) et l'**anglais britannique** (Pré-A1 à C2 + IT), tous deux dans le **modèle V10 en 3 zones** avec audios HD à la demande, pages mobiles par module et 250 exercices commentés par langue, publiée en site statique.

**Accès en ligne :** [https://briito-yuri.github.io/LanguageStudy/](https://briito-yuri.github.io/LanguageStudy/)

## Aperçu

![Hub LanguageStudy avec cartes Allemand V10 et Anglais britannique en thème sombre](docs/images/hub-dark.png)
*Hub unifié de langues donnant un accès direct à l'allemand (V10) et à l'anglais britannique en thème sombre.*

![Guide d'allemand Pré-A1 à C2 dans la mise en page V10 en trois zones](docs/images/alemao-v10.png)
*Guide d'allemand du Pré-A1 au C2 dans la mise en page V10 en trois zones avec tiroir audio et exercices.*

## Pourquoi j'ai créé ce projet

J'avais besoin d'un support personnel, sans distractions, sans compte ni paywall, pour apprendre l'allemand de zéro jusqu'au niveau C2 (y compris le vocabulaire technique IT) et réviser l'anglais britannique au même endroit, aussi bien sur mobile que sur ordinateur.

Auparavant, les deux supports vivaient dans deux dépôts séparés (`GermanyStudy` et `EnglishStudy`). Les réunir dans un seul hub permet de passer rapidement d'une langue à l'autre, de garder un thème clair/sombre synchronisé et de reprendre la dernière langue consultée.

## Choix techniques

- **Site statique sans étape de build :** HTML, CSS et JavaScript natifs servis directement sur GitHub Pages avec un fichier `.nojekyll`, sans bundler ni dépendances externes.
- **Polices intégrées pour le mode hors ligne :** Les polices du guide allemand V10 sont embarquées en `@font-face` (`woff2` en base64) afin que la mise en page reste lisible même sans connexion internet.
- **Chemins 100 % relatifs :** Tous les liens et ressources pointent en relatif vers `alemao/`, `alemao/audios/`, `alemao/exercicios/` et `ingles/`, assurant un fonctionnement fiable sur les sous-chemins GitHub Pages comme en local.
- **Parité complète V10 (Allemand & Anglais britannique) :** Les deux cours utilisent des pages légères par partie optimisées mobile dans le modèle V10 en 3 zones (Comprendre, Visualiser, Tester), des audios MP3 HD à la demande (78 pistes + 470 clips en allemand ; 80 pistes + 675 clips en anglais britannique `en-GB`) et 20 pages d'exercices et corrigés commentés (10 fiches + 10 corrigés = 250 questions par langue).
- **État partagé via `localStorage` :** Synchronise le thème clair/sombre entre le hub et les guides (`tema-v10` et `tema`) et mémorise la dernière langue ouverte (`ultimo-idioma-estudo`) pour afficher une barre de reprise rapide sur l'accueil.

## Structure du projet

```text
LanguageStudy/
├── index.html                  # Accueil avec cartes de langues, synchronisation du thème et reprise
├── .nojekyll                   # Désactive Jekyll sur GitHub Pages
├── alemao/
│   ├── index.html              # Guide complet d'allemand (Pré-A1 à C2 + IT, modèle V10)
│   ├── audios/
│   │   ├── manifesto.json      # Index des 78 pistes MP3 HD
│   │   ├── palavras-hd.json    # 470 clips de prononciation
│   │   └── *.mp3               # 78 fichiers MP3
│   └── exercicios/
│       ├── index.html          # Sommaire des exercices
│       ├── lista-parte*.html   # 10 listes d'exercices
│       └── gabarito-parte*.html# 10 corrigés commentés
└── ingles/
    ├── index.html              # Hub d'anglais britannique (Pré-A1 à C2 + IT, modèle V10)
    ├── parte-1.html..parte-8.html  # Modules légers mobile + referencias.html
    ├── audios/
    │   ├── manifesto.json      # Index des 80 pistes MP3 UK HD
    │   ├── palavras-index.json # Index à la demande des 675 clips de prononciation (w/*.mp3)
    │   └── *.mp3               # 80 fichiers MP3 UK HD
    └── exercicios/
        ├── index.html          # Sommaire des exercices
        ├── lista-parte*.html   # 10 listes d'exercices (250 questions)
        └── gabarito-parte*.html# 10 corrigés commentés
```

## Accéder en ligne et exécuter en local

- **En ligne :** [https://briito-yuri.github.io/LanguageStudy/](https://briito-yuri.github.io/LanguageStudy/)
- **En local :** Cloner le dépôt et lancer un serveur HTTP local pour que le navigateur puisse charger les manifestes JSON audio sans blocage :

```bash
git clone https://github.com/briito-yuri/LanguageStudy.git
cd LanguageStudy
python3 -m http.server 8000
```

Ouvrir ensuite `http://localhost:8000` dans le navigateur.
