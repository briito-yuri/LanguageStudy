# LanguageStudy

[English](README.md) | [Português](README.pt.md) | **Deutsch** | [Français](README.fr.md)

Persönlicher Lern-Hub für **Deutsch** (Vor-A1 bis C2 + IT) und **Britisches Englisch** (Vor-A1 bis C2 + IT), beide im **V10-3-Zonen-Layout** mit HD-Audios auf Abruf, mobiloptimierten Modulseiten und je 250 kommentierten Aufgaben, veröffentlicht als statische Website.

**Online aufrufen:** [https://briito-yuri.github.io/LanguageStudy/](https://briito-yuri.github.io/LanguageStudy/)

## Vorschau

![LanguageStudy-Hub mit Karten für Deutsch V10 und Britisches Englisch im dunklen Design](docs/images/hub-dark.png)
*Gemeinsamer Sprach-Hub mit direktem Einstieg zu Deutsch (V10) und Britischem Englisch im dunklen Design.*

![Deutsch-Leitfaden Vor-A1 bis C2 im dreiteiligen V10-Layout](docs/images/alemao-v10.png)
*Deutsch-Leitfaden von Vor-A1 bis C2 im dreiteiligen V10-Layout mit Audioleiste und Übungen.*

## Warum ich dieses Projekt gebaut habe

Ich brauchte eigenes Lernmaterial ohne Ablenkung, Anmeldung oder Paywall, um Deutsch von Grund auf bis C2 (einschließlich technischem IT-Vokabular) zu lernen und Britisches Englisch am selben Ort zu wiederholen — zuverlässig auf dem Smartphone wie am Desktop.

Zuvor lagen beide Leitfäden in getrennten Repositories (`GermanyStudy` und `EnglishStudy`). Die Zusammenführung in einen einzigen Hub ermöglicht schnelles Wechseln zwischen den Sprachen, ein synchronisiertes Hell-/Dunkel-Design und die direkte Fortsetzung der zuletzt gelernten Sprache.

## Technische Entscheidungen

- **Statische Website ohne Build-Schritt:** Reines HTML, CSS und JavaScript, direkt über GitHub Pages mit `.nojekyll` ausgeliefert — ohne Bundler und ohne Abhängigkeiten.
- **Offline-fähige Schriftarten:** Die Schriftarten im deutschen V10-Leitfaden sind direkt per `@font-face` (`woff2` in Base64) eingebettet, sodass die Seite auch ohne Internetverbindung sauber dargestellt wird.
- **100 % relative Pfade:** Alle Links und Mediendateien verweisen relativ auf `alemao/`, `alemao/audios/`, `alemao/exercicios/` und `ingles/`, damit das Projekt sowohl unter GitHub-Pages-Unterpfaden als auch lokal stabil läuft.
- **Volle V10-Parität (Deutsch & Britisches Englisch):** Beide Kurse nutzen mobiloptimierte Einzelseiten pro Teil im 3-Zonen-Modell (Verstehen, Visualisieren, Testen), HD-MP3-Audios auf Abruf (78 Tracks + 470 Clips auf Deutsch; 80 Tracks + 675 Clips auf Britischem Englisch `en-GB`) und je 20 Übungs- und Lösungsseiten (10 Aufgabenlisten + 10 kommentierte Lösungen = 250 Aufgaben pro Sprache).
- **Synchronisierter Zustand über `localStorage`:** Das gewählte Farbschema wird über die Schlüssel `tema-v10` und `tema` zwischen Hub und Kursen abgeglichen; `ultimo-idioma-estudo` merkt sich die zuletzt geöffnete Sprache für die Schnellfortsetzung auf der Startseite.

## Projektstruktur

```text
LanguageStudy/
├── index.html                  # Startseite mit Sprachwahl, Theme-Sync und Fortsetzen-Leiste
├── .nojekyll                   # Statische Auslieferung ohne Jekyll auf GitHub Pages
├── alemao/
│   ├── index.html              # Vollständiger Deutschkurs (Vor-A1 bis C2 + IT, Modell V10)
│   ├── audios/
│   │   ├── manifesto.json      # Index der 78 HD-MP3-Dateien
│   │   ├── palavras-hd.json    # 470 Aussprache-Clips
│   │   └── *.mp3               # 78 MP3-Audiodateien
│   └── exercicios/
│       ├── index.html          # Übungsübersicht
│       ├── lista-parte*.html   # 10 Übungslisten
│       └── gabarito-parte*.html# 10 kommentierte Lösungen
└── ingles/
    ├── index.html              # Englisch-Hub (Vor-A1 bis C2 + IT, Modell V10)
    ├── parte-1.html..parte-8.html  # Mobiloptimierte Modulseiten + referencias.html
    ├── audios/
    │   ├── manifesto.json      # Index der 80 britischen HD-MP3-Tracks
    │   ├── palavras-index.json # On-Demand-Index der 675 Aussprache-Clips (w/*.mp3)
    │   └── *.mp3               # 80 britische HD-MP3-Audiodateien
    └── exercicios/
        ├── index.html          # Übungsübersicht
        ├── lista-parte*.html   # 10 Übungslisten (250 Aufgaben)
        └── gabarito-parte*.html# 10 kommentierte Lösungen
```

## Online nutzen und lokal ausführen

- **Online:** [https://briito-yuri.github.io/LanguageStudy/](https://briito-yuri.github.io/LanguageStudy/)
- **Lokal:** Repository klonen und einen einfachen lokalen HTTP-Server starten, damit der Browser die Audio-JSON-Manifeste ohne Einschränkung lädt:

```bash
git clone https://github.com/briito-yuri/LanguageStudy.git
cd LanguageStudy
python3 -m http.server 8000
```

Anschließend `http://localhost:8000` im Browser öffnen.
