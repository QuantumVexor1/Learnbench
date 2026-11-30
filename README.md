# Learnbench v2.0

![Version](https://img.shields.io/badge/Version-2.0-596bd8?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-17a6a0?style=flat-square)
![AI Generated](https://img.shields.io/badge/AI%20Generated-99%25-blueviolet?style=flat-square)
![Built with](https://img.shields.io/badge/Stack-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-orange?style=flat-square)

**Languages / Sprachen:** [🇬🇧 English](#-english) | [🇩🇪 Deutsch](#-deutsch)

---

## 🇬🇧 English

### Overview
**Learnbench v2.0** is a standalone, single-file web application designed as an all-in-one digital study space. Built entirely in vanilla HTML, CSS, and JavaScript with zero external dependencies, it runs directly in any modern browser and stores all user-created data locally via `localStorage`.

> **AI Transparency Notice:** Approximately **99%** of this codebase was generated with the assistance of Artificial Intelligence.

### Key Features
* **Mathematics & Scientific Calculator:** Standard arithmetic, parentheses, keyboard input, and expression evaluation.
* **Physics Lab & Unit Calculator:**
  * Multi-operand physics calculator supporting up to 5 quantities with automatic SI-unit conversion and dimensional checking.
  * Dedicated solvers for speed ($v = s/t$), Ohm's law ($U = R \cdot I$), density ($\rho = m/V$), and wave speed ($v = \lambda \cdot f$), plus concise mechanics, thermodynamics, and optics summaries.
* **Chemistry Suite & Periodic Table:**
  * Calculators for amount of substance ($n = m/M$), mass concentration, density, and automatic molar mass parsing from chemical formulas (including brackets like `Ca(OH)2`).
  * Interactive 118-element Periodic Table with search, atomic mass, approximate density, and one-click flashcard creation.
* **Interactive Flashcards:** Create custom decks or study built-in collections (Formulas, Elements, Geography, History, Biology, Physics, Math, Chemistry) with shuffle and self-assessment modes.
* **Geography Lab:** Interactive 10-round quiz modes (Country ↔ Capital, Flag recognition, Continent matching) alongside an atlas covering climate zones, plate tectonics, hydrology, and urban geography.
* **World History Timeline:** Filterable and searchable chronological timeline spanning from the Stone Age to contemporary events, complete with era tags, key terms, and Wikimedia Commons imagery.
* **Biology & Interactive Body Atlas:** Clickable schematic human body map detailing major organs, paired with study modules on cell biology, microorganisms, genetics, and ecosystems.
* **Language & Coding References:**
  * **English Grammar Guide:** Overview of the 12 main tenses, pronouns, question tags, and common mistakes.
  * **Programming Guide & Coding Studio:** Live sandboxed HTML/CSS/JS previewer plus syntax guides and static code previews for Python, C, Java, C++, and C#.
* **Productivity & Organization Tools:**
  * **Rich-Text Editor:** Formatting controls, font sizing, live word counter, and `.txt` export.
  * **Spreadsheet Table:** Editable cells with custom styling (bold, italic, underline, colors, font size) and `.csv` export.
  * **Task Manager & Study Timer:** To-do list with progress tracking and a customizable countdown timer with Web Audio API sound alerts and browser notifications.
* **Customization & Data Portability:** Bilingual UI (`EN` / `DE`), Dark/Light theme toggle, simulated Mobile/Desktop viewport preview, granular data deletion, and full JSON backup export/import.

### Getting Started
1. Download `index.html`.
2. Open the file directly in any modern web browser (Chrome, Firefox, Edge, Safari) — no build tools, servers, or internet connection required (except for optional historical images from Wikimedia Commons).
3. To host on **GitHub Pages**, push `index.html` to your repository and enable GitHub Pages in your repository settings.

### Privacy & Local Storage
All flashcards, tasks, notes, table entries, and theme/language preferences are stored exclusively in your browser's `localStorage`. No user data is sent to external servers.

### Credits & License
* **Author:** QuantumVexor1 (2026)
* **Development:** 99% AI-assisted
* **License:** Licensed under the **MIT License** — see below for details.

---

## 🇩🇪 Deutsch

### Überblick
**Learnbench v2.0** ist eine eigenständige Single-File-Webanwendung und dient als vielseitige digitale Lernumgebung. Die Anwendung basiert vollständig auf reinem HTML, CSS und JavaScript ohne externe Abhängigkeiten, läuft direkt in jedem modernen Browser und speichert alle eigenen Lerninhalte lokal im `localStorage`.

> **KI-Transparenzhinweis:** Etwa **99 %** dieses Quellcodes wurden mithilfe Künstlicher Intelligenz erstellt.

### Hauptfunktionen
* **Mathematik & Wissenschaftlicher Rechner:** Grundrechenarten, Klammerrechnung, Tastaturunterstützung und direkte Formelauswertung.
* **Physik-Labor & Einheitenrechner:**
  * Physikalischer Rechner für bis zu 5 Größen mit automatischer SI-Einheitenumrechnung und Dimensionsprüfung.
  * Spezialrechner für Geschwindigkeit ($v = s/t$), Ohmsches Gesetz ($U = R \cdot I$), Dichte ($\rho = m/V$) und Wellengeschwindigkeit ($v = \lambda \cdot f$) sowie kompakte Wissenstexte zu Mechanik, Thermodynamik, Elektrizität und Optik.
* **Chemie-Werkzeuge & Periodensystem:**
  * Rechner für Stoffmenge ($n = m/M$), Massenkonzentration, Dichte und automatische Berechnung der molaren Masse aus Summenformeln (inkl. Klammern wie `Ca(OH)2`).
  * Interaktives Periodensystem mit allen 118 Elementen, Suchfunktion, Atommasse, Richtwerten zur Dichte und direkter Übernahme als Karteikarte.
* **Interaktive Karteikarten:** Eigene Lernkarten erstellen oder integrierte Decks (Formeln, Elemente, Geografie, Geschichte, Biologie, Physik, Mathematik, Chemie) mit Mischfunktion lernen.
* **Geografie-Labor:** Interaktive Quiz-Runden (Land ↔ Hauptstadt, Flaggen erkennen, Kontinente zuordnen) sowie kompaktes Atlaswissen zu Klimazonen, Plattentektonik, Wasserkreislauf und Stadtgeografie.
* **Geschichts-Zeitstrahl:** Chronologischer Zeitstrahl von der Steinzeit bis zur Gegenwart mit Epochenfilter, Suchfunktion, Fachbegriffen und eingebundenen Bildern von Wikimedia Commons.
* **Biologie & Interaktiver Körperatlas:** Klickbare schematische Körpergrafik mit Erklärungen zu wichtigen Organen sowie Lernkarten zu Zellbiologie, Mikroorganismen, Genetik und Ökosystemen.
* **Sprach- & Programmier-Referenzen:**
  * **English Grammar:** Zweisprachige Übersicht zu den 12 wichtigsten Zeitformen, Pronomen, Question Tags und typischen Fehlern.
  * **Programmierbuch & Coding-Studio:** Live-Sandbox-Vorschau für HTML/CSS/JS sowie Grundlagen und Code-Vorschauen für Python, C, Java, C++ und C#.
* **Produktivitäts- & Organisationswerkzeuge:**
  * **Texteditor:** Formatierungsoptionen, Schriftgrößenwahl, Live-Wortzähler und `.txt`-Export.
  * **Tabelle:** Editierbare Zellen mit individueller Formatierung (Fett, Kursiv, Unterstrichen, Farben, Schriftgröße) und `.csv`-Export.
  * **Aufgabenplaner & Lerntimer:** Aufgabenliste mit Fortschrittsanzeige sowie einstellbarer Countdown-Timer mit akustischem Signal (Web Audio API) und Browser-Benachrichtigung.
* **Anpassung & Datensicherung:** Zweisprachige Oberfläche (`DE` / `EN`), Dark/Light Mode, umschaltbare Desktop-/Handy-Vorschau, gezieltes Löschen einzelner Datenbereiche sowie vollständiger JSON-Export und -Import.

### Installation & Nutzung
1. Lade die Datei `index.html` herunter.
2. Öffne die Datei direkt in einem modernen Webbrowser (Chrome, Firefox, Edge, Safari) — es werden weder Server noch Build-Tools benötigt (eine Internetverbindung ist nur für optionale historische Bilder von Wikimedia Commons erforderlich).
3. Für das Hosting über **GitHub Pages** genügt es, die Datei als `index.html` ins Repository hochzuladen und GitHub Pages in den Einstellungen zu aktivieren.

### Datenschutz & Lokale Speicherung
Alle Karteikarten, Aufgaben, Notizen, Tabellendaten sowie Sprach- und Design-Einstellungen werden ausschließlich lokal im `localStorage` des Browsers gespeichert. Es werden keine persönlichen Daten an externe Server übertragen.

### Credits & Lizenz
* **Urheber:** QuantumVexor1 (2026)
* **Entwicklung:** 99 % KI-generiert
* **Lizenz:** Veröffentlicht unter der **MIT-Lizenz** (siehe unten).
