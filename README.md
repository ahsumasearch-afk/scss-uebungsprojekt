# Nabe 7 – Übungsprojekt für HTML, SCSS und Bootstrap 5

Fünfseitige Website einer Fahrradwerkstatt zum Nachbauen. Drittes Projekt der
Reihe nach dem [Café](https://github.com/ahsumasearch-afk/html-css-uebungsprojekt)
(HTML/CSS) und dem [Hostel](https://github.com/ahsumasearch-afk/bootstrap-uebungsprojekt)
(Bootstrap) – neu dazu kommt **SCSS**.

**Das Ziel ansehen:** <https://ahsumasearch-afk.github.io/scss-uebungsprojekt/>
**Alle Medien & Icons:** <https://ahsumasearch-afk.github.io/scss-uebungsprojekt/medien.html>

Bootstrap kommt per CDN. Die Fotos liegen als JPG im Projekt, die Icons als SVG.
Installiert werden muss nur ein Sass-Kompiler.

## Ordner

```
scss-uebungsprojekt/
├── BRIEFING.md       ← eine Seite: Auftrag, Regeln, Abgabe
├── AUFGABE.md        ← dieselbe Aufgabe in 15 Schritten, mit Checkliste
├── SPICKZETTEL.md    ← SCSS von Variablen bis @each, mit Fehlertabelle
├── TEXTE.md          ← alle Texte der fünf Seiten, nach Abschnitt sortiert
├── MEDIEN.md         ← alle Bilder und Icons mit Einbinde-Code
├── medien.html       ← dieselbe Übersicht zum Anschauen
├── medien.zip        ← img/ und icons/ gebündelt
├── vorschau/         ← Screenshots aller fünf Seiten plus Handy-Ansicht
├── start/            ← hier arbeitet der Schüler
│   ├── index.html    ← Kopf und Fuß fertig, Abschnitte als Aufgabe
│   ├── werkstatt.html · verleih.html · ueber-uns.html · kontakt.html
│   ├── scss/         ← Variablen und Basis fertig; Mixins und style.scss sind Aufgabe
│   ├── css/style.css  ← wird erzeugt, nie von Hand bearbeiten
│   └── img/ (17) · icons/ (15)
└── index.html        ← Einstieg mit den Screenshots
```

Eine fertige Lösung liegt bewusst **nicht** im Repo – das Ziel sind die Screenshots
in `vorschau/`.

## Die fünf Seiten

| Seite | Was darin geübt wird |
|---|---|
| **Start** | Held mit CSS-Hintergrund, Raster, eigene Komponenten, Listengruppe, Cards, Karussell, CSS-Grid, farbiges Band |
| **Werkstatt** | Bild-Text-Blöcke mit `order`, Preistabelle, Akkordeon, Modal mit `data`-Attribut |
| **Verleih** | Cards mit Abzeichen, Reiter (Tabs), Alert |
| **Über uns** | Zeitleiste mit `::before`, Zahlenband, Team-Karten |
| **Kontakt** | Formular im Raster mit Bootstraps Validierung |

## Was geübt wird

**SCSS**

| Thema | Wo |
|---|---|
| Variablen statt Farbwerte | `_variablen.scss` – im restlichen SCSS steht kein Hex-Wert |
| Teildateien und `@use` | drei Grunddateien, eingebunden mit Kürzel |
| Verschachtelung und `&` | alle Komponenten |
| BEM | `.merkmal`, `.merkmal__icon`, `.marke--verleih` |
| Mixins mit Parametern | `flaeche()`, `kasten()`, `anheben()` – schreibt er selbst |
| Mixin mit `@content` | `ab("lg")` ersetzt jede eigene Media Query – schreibt er selbst |
| Maps und `@each` | aus `$akzente` entstehen Hilfsklassen von allein |
| Interpolation `#{…}` | Sass-Variable in eine CSS-Variable schreiben |
| CSS-Grid an einer Stelle | Öffnungszeiten als `dl` mit zwei Spalten |

**Bootstrap**: Raster, Navbar mit Burger, Cards, Listengruppe, Tabellen,
Akkordeon, Reiter, Karussell, Modal, Alerts, Abzeichen, Formularvalidierung –
und das Umfärben über `--bs-*`-Variablen statt `!important`.

## Sass starten

In VS Code: Erweiterung „Live Sass Compiler" installieren, als Zielordner `css`
eintragen und unten auf „Watch Sass" klicken. Im Terminal ginge auch:

```bash
npm install -g sass
sass --watch scss/style.scss css/style.css
```

## Loslegen

1. Repo herunterladen (**Code → Download ZIP**) und entpacken.
2. Die [Screenshots](https://ahsumasearch-afk.github.io/scss-uebungsprojekt/) ansehen –
   so soll es am Ende aussehen.
3. `BRIEFING.md` lesen, `SPICKZETTEL.md` daneben offen lassen.
   Wer es Schritt für Schritt will, nimmt `AUFGABE.md`.
4. Sass starten und in `start/` arbeiten.

## Lizenz

Texte, Code, Logo und Karte sind für dieses Projekt erstellt und frei für Unterricht
und private Nutzung verwendbar. Die Werkstatt Nabe 7 ist erfunden.

| Was | Woher | Lizenz |
|---|---|---|
| 11 Fotos | [Pexels](https://www.pexels.com) | Pexels-Lizenz – kostenlos, auch kommerziell, keine Namensnennung nötig |
| 15 Icons | [Tabler Icons](https://tabler.io/icons) | MIT |
| Bootstrap 5.3.3 | [getbootstrap.com](https://getbootstrap.com) | MIT |
