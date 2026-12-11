# Briefing – „Nabe 7"

**Auftrag:** Bau die Website einer Fahrradwerkstatt nach – fünf Seiten.
**Technik:** HTML, SCSS, Bootstrap 5 (kommt per CDN, nichts zu installieren).
**Zeit:** 16 Stunden, also zwei Arbeitstage.
**Vorlage:** die Screenshots unter
<https://ahsumasearch-afk.github.io/scss-uebungsprojekt/> – mehr gibt es nicht.
Eine fertige Lösung zum Abgucken existiert nicht.

---

## Was du bekommst

| Im Ordner `start/` | |
|---|---|
| `img/`, `icons/` | alle Bilder und Icons, fertig zugeschnitten |
| `scss/_variablen.scss` | Farben, Abstände, Breakpoints |
| `scss/_basis.scss` | Grundeinstellungen, Schrift und Grundfarben |
| `scss/style.scss` | Abschnitt 2 und 3 fertig als Vorlage, der Rest sind Kommentare |
| `index.html` | Kopf und Fuß fertig |
| | das JavaScript für Modal und Formularprüfung |

## Was du baust

1. **`_mixins.scss`** – die Datei ist leer. Vier Mixins: `ab()`, `flaeche()`,
   `kasten()`, `anheben()`. Was sie können müssen, steht in der Datei.
2. **`style.scss`** – alle Komponenten. Welche, steht als Kommentar drin.
3. **Fünf HTML-Seiten:**

| Seite | Was hineingehört |
|---|---|
| `index.html` | Held, Markenleiste, vier Merkmale, drei Schritte, Preisliste, drei Cards, Karussell, Zitate, Anfahrt, farbiges Band |
| `werkstatt.html` | drei Bild-Text-Blöcke, Preistabelle, Akkordeon, Modal |
| `verleih.html` | drei Cards mit Abzeichen, zwei Reiter mit Tabellen, Hinweis |
| `ueber-uns.html` | Zeitleiste, Zahlenband, drei Team-Karten |
| `kontakt.html` | Kontaktzeilen, Karte, Formular mit Pflichtfeldprüfung |

---

## Fünf Regeln, an denen ich es ansehe

1. In `style.scss` steht **kein** Farbwert – alles kommt aus `_variablen.scss`.
2. **Keine** eigene `@media`-Regel. Breakpoints laufen über `@include m.ab("lg")`.
3. Klassennamen nach BEM: `.block`, `.block__element`, `.block--variante`.
4. Verschachtelung höchstens drei Ebenen tief.
5. `css/style.css` bearbeitest du **nie** von Hand – die Datei wird erzeugt.

## So fängst du an

1. In VS Code die Erweiterung **„Live Sass Compiler"** installieren,
   als Zielordner `css` eintragen, unten auf **„Watch Sass"** klicken.
   Test: Setz in `_variablen.scss` `$petrol-dunkel` auf `#ff0000` und speichere.
   Wird die Leiste oben rot, läuft alles – dann zurückstellen.
2. `_variablen.scss` und `_basis.scss` einmal lesen.
3. Die vier Mixins schreiben. Danach die Seiten, Abschnitt für Abschnitt.

## Wenn du nicht weiterkommst

- **[TEXTE.md](TEXTE.md)** – alle Texte der fünf Seiten, nach Abschnitt sortiert.
  Von dort kopieren, nicht von den Screenshots abtippen.
- **[SPICKZETTEL.md](SPICKZETTEL.md)** – SCSS von Variablen bis `@each`,
  hinten eine Tabelle mit den häufigsten Fehlern.
- **[AUFGABE.md](AUFGABE.md)** – dieselbe Aufgabe in 15 Schritten, ausführlich.
- **[MEDIEN.md](MEDIEN.md)** – jedes Bild und Icon mit fertigem Einbinde-Code.
- Und sonst: frag mich. Lieber eine Frage als eine Stunde raten.

## Abgabe

Der Ordner `start/` mit deinem Stand – inklusive `scss/` und `css/`.
Fenster vorher schmal ziehen, alle fünf Seiten durchklicken, Konsole mit F12
auf Fehler prüfen.
