# Aufgabe: Website „Nabe 7" mit HTML, SCSS und Bootstrap 5

Du baust die Website einer Fahrradwerkstatt nach: eine Startseite und vier
Unterseiten. Neu gegenüber den letzten beiden Projekten ist **SCSS** – du
schreibst also kein CSS mehr direkt, sondern lässt es erzeugen.

Die Kurzfassung auf einer Seite steht in **[BRIEFING.md](BRIEFING.md)**.

**Zeitrahmen:** 16 Stunden (2 Arbeitstage), gut auf mehrere Tage aufteilbar.
**Voraussetzung:** HTML, CSS und die Bootstrap-Grundlagen aus dem Hostel-Projekt.

---

## Das Ziel

| Seite | Datei | Screenshot |
|---|---|---|
| Startseite | `index.html` | [vorschau/start.jpg](vorschau/start.jpg) |
| Werkstatt & Preise | `werkstatt.html` | [vorschau/werkstatt.jpg](vorschau/werkstatt.jpg) |
| Verleih | `verleih.html` | [vorschau/verleih.jpg](vorschau/verleih.jpg) |
| Über uns | `ueber-uns.html` | [vorschau/ueber-uns.jpg](vorschau/ueber-uns.jpg) |
| Kontakt | `kontakt.html` | [vorschau/kontakt.jpg](vorschau/kontakt.jpg) |
| Startseite am Handy | – | [vorschau/start-handy.jpg](vorschau/start-handy.jpg) |

Du arbeitest im Ordner `start/`. Eine fertige Lösung zum Nachschauen gibt es nicht –
dein Vergleich sind die Screenshots oben. Wenn du an einer Stelle wirklich feststeckst,
frag nach.

**Was dir schon gegeben ist:**

- alle Bilder und Icons in `start/img/` und `start/icons/`
- sämtliche Texte in `TEXTE.md` – abtippen musst du nichts
- `_variablen.scss` und `_basis.scss` – vollständig
- `_mixins.scss` – leer, nur mit Beschreibung: die vier Mixins schreibst du selbst
- in `style.scss` die Abschnitte 2 und 3 als Vorlage
- in `index.html` Kopf und Fuß als Vorlage
- das JavaScript für Modal und Formularprüfung

---

## Schritt 0 – Sass zum Laufen bringen

SCSS versteht kein Browser. Es muss vorher in CSS übersetzt werden.

In VS Code: Erweiterung **„Live Sass Compiler"** installieren, in den
Einstellungen als Ziel `css` eintragen und unten in der Leiste auf
**„Watch Sass"** klicken. Ab jetzt entsteht bei jedem Speichern neues CSS.

Teste, ob es läuft: Ändere in `_variablen.scss` `$petrol-dunkel` auf `#ff0000`,
speichere, lade `index.html` neu. Ist die Leiste oben rot, passt alles – dann
den Wert wieder zurücksetzen.

> **Wichtig:** `css/style.css` bearbeitest du ab jetzt **nie** von Hand.
> Die Datei wird bei jedem Speichern überschrieben.

---

## Die Schritte

### Schritt 1 – Die Grunddateien lesen
Bevor du etwas schreibst: Öffne `_variablen.scss` und `_basis.scss` und lies sie
einmal durch. Dort stehen alle Farben, Abstände, Breakpoints und die
Grundeinstellungen. Du wirst sie ständig brauchen – und du darfst sie auch
anpassen, wenn dir etwas besser gefällt.

Beantworte für dich: Warum steht in `_basis.scss` `--bs-link-color` statt
`a { color: … }`?

### Schritt 2 – Die vier Mixins schreiben
`_mixins.scss` ist leer. Drin stehen nur die Beschreibungen, was die vier
Mixins können müssen: `ab()`, `flaeche()`, `kasten()` und `anheben()`.
Schreib sie, bevor du mit den Komponenten anfängst – du brauchst sie danach
auf jeder Seite.

Das wichtigste ist `ab()`. Damit ersetzt du jede eigene Media Query:

```scss
.held {
  min-height: 62vh;

  @include m.ab("lg") {
    min-height: 78vh;
  }
}
```

Dafür brauchst du zwei Dinge aus dem Spickzettel: `@content` für den Block in
den geschweiften Klammern und `map.get()`, um die Breite über den Namen aus
`$bp` zu holen.

Wenn die vier stehen, geh zurück in `style.scss`: An zwei Stellen stehen dort
noch zwei einzelne Zeilen mit dem Kommentar `// später: @include m.flaeche(…)`.
Tausch sie gegen den Mixin-Aufruf. Das CSS danach muss gleich aussehen – wenn
die Seite sich verändert, stimmt etwas mit deinem Mixin nicht.

### Schritt 3 – Held
Der erste eigene Abschnitt in `style.scss`. Das Hintergrundbild kommt aus dem
SCSS, nicht aus dem HTML:

```scss
background-image: linear-gradient(…, …), url("../img/hero.jpg");
```

Zwei halbdurchsichtige Petroltöne im Verlauf sorgen dafür, dass die weiße
Schrift lesbar bleibt. Für die größere Mindesthöhe ab Laptop nimmst du das
Mixin `ab("lg")` – **keine eigene `@media`-Regel**.

### Schritt 4 – BEM üben: Merkmale und Schritte
Vier Kästen mit Icon, danach drei nummerierte Kästen. Beide bauen auf demselben
Muster auf:

```scss
.merkmal {
  // Regeln für den Block

  &__icon { … }     // wird zu .merkmal__icon
  &__titel { … }    // wird zu .merkmal__titel
}
```

Die Ziffer beim Schritt sitzt halb über dem Kasten: `position: absolute` am
Kreis, `position: relative` am Kasten.

Für den Hebe-Effekt beim Überfahren gibt es das Mixin `anheben`. Schreib die
Bewegung nicht selbst – und achte darauf, dass jede Hover-Änderung weich
überblendet (300 ms, steckt schon in `$uebergang`).

### Schritt 5 – Raster mit Bootstrap
Die Kästen selbst sind deine Komponenten, die Anordnung macht Bootstrap:
`container` → `row g-4` → `col-6 col-lg-3`. Schreib dafür **kein** eigenes
`display: grid`.

### Schritt 6 – Karten, Stimmen, Band
Die Verleih-Vorschau nutzt Bootstraps `card`, die Zitate deine eigene
Komponente `.stimme`. Das ist genau die Entscheidung, um die es geht:
Gibt es das Bauteil bei Bootstrap, nimm es. Gibt es das Aussehen nicht,
bau eine eigene Klasse.

### Schritt 7 – Markenleiste und Leistungsliste
Zwei Abschnitte, die ohne Bootstrap-Bauteil auskommen – fast.

Die **Markenleiste** ist ein schmaler Streifen unter dem Held: links eine kleine
Zeile, rechts sechs Marken. Hier machst du den Bootstrap-Container selbst zur
Flexbox und schaltest ihn ab `md` von untereinander auf nebeneinander um –
wieder mit `ab("md")`, nicht mit einer eigenen `@media`-Regel.

Die **Leistungsliste** nimmt Bootstraps `list-group` mit `list-group-flush`
(Linien zwischen den Zeilen, kein Rahmen außen). Die Aufteilung jeder Zeile in
Arbeit, Dauer und Preis ist dann wieder deine Sache:

```scss
.leistungen {
  &__zeile { display: flex; … }
  &__name  { flex: 1 1 60%; }
  &__preis { text-align: right; }
}
```

### Schritt 8 – Galerie und Anfahrt
Das **Karussell** ist das erste Bauteil, das du nur über `data-bs-`-Attribute
steuerst – ohne eine Zeile eigenes JavaScript:

```html
<div id="galerie-bilder" class="carousel slide" data-bs-ride="carousel">
```

Punkte und Pfeile zeigen mit `data-bs-target` auf genau diese `id`. Jeder Pfeil
braucht außerdem einen Text für Screenreader (`visually-hidden`).

Zwei Dinge musst du im SCSS nachhelfen: runde Ecken schneiden die Bilder nur ab,
wenn der Rahmen `overflow: hidden` bekommt. Und Bootstrap blendet die
Bildunterschrift am Handy aus – stell sie wieder auf `display: block` und leg
einen Verlauf darunter, damit der Text lesbar bleibt.

Bei der **Anfahrt** üben wir CSS-Grid an genau einer Stelle, an der es besser
passt als Flexbox: die Öffnungszeiten als `dl` mit zwei Spalten.

```scss
.zeiten {
  display: grid;
  grid-template-columns: auto 1fr;
}
```

### Schritt 9 – Kopf und Fuß auf alle Seiten
Jetzt die vier Unterseiten anlegen. Kopf und Fuß von `index.html` übernehmen
und pro Seite nur den aktiven Menüpunkt umhängen (`.active` plus
`aria-current="page"` am Link der jeweiligen Seite).

### Schritt 10 – Werkstattseite
- Seitenkopf mit Brotkrumen
- drei Blöcke aus Bild und Text; beim mittleren liegt das Bild ab `lg` rechts,
  ohne dass du die Reihenfolge im Quelltext änderst
- Preistabelle mit `caption`, auf dem Handy seitlich scrollbar
- vier Fragen als Akkordeon, immer nur eine offen, die erste beim Laden auf
- ein Modal, das anzeigt, welche Leistung angeklickt wurde

### Schritt 11 – Verleihseite
Drei Cards gleicher Höhe mit Abzeichen, danach zwei Reiter mit je einer
Tabelle und ein Hinweis als Alert.

### Schritt 12 – Über uns
Die Zeitleiste ist der kniffligste Teil: eine Liste ohne Punkte, die senkrechte
Linie als `&::before` am Block, die Kreise als `&::before` am Eintrag. Der
letzte Eintrag bekommt unten keinen Abstand mehr – dafür gibt es `&:last-child`.

### Schritt 13 – Kontaktseite
Formular im Raster, jedes Pflichtfeld mit eigener Fehlermeldung, dazu
Bootstraps `needs-validation`. Das JavaScript ist vorgegeben.

### Schritt 14 – Bootstrap umfärben
Zum Schluss die Knöpfe: Sie sind noch Bootstrap-Blau. Färbe sie über
CSS-Variablen um, nicht mit `!important`:

```scss
.btn-primary {
  --bs-btn-bg: #{v.$petrol};
  --bs-btn-hover-bg: #{v.$petrol-hell};
}
```

Das `#{…}` braucht es, weil eine Sass-Variable in eine CSS-Variable
hineingeschrieben wird.

### Schritt 15 – Durchsehen
Fenster schmal ziehen, alle fünf Seiten durchklicken, Konsole mit F12 prüfen.

---

## Checkliste

**HTML**
- [ ] Jede Seite hat genau ein `<h1>`
- [ ] Alle Bilder haben ein `alt`; Deko-Icons `alt=""`
- [ ] Der aktive Menüpunkt stimmt auf jeder der fünf Seiten
- [ ] Modal, Akkordeon, Reiter, Karussell und Burger-Menü funktionieren
- [ ] Das Formular meckert bei leeren Pflichtfeldern

**SCSS**
- [ ] In `style.scss` steht **kein** einziger roher Farbwert – alles kommt aus `_variablen.scss`
- [ ] Deine vier Mixins stehen in `_mixins.scss` und werden auch überall benutzt
- [ ] Du hast **keine** eigene `@media`-Regel geschrieben, nur `@include m.ab(…)`
- [ ] Jeder Block ist nach BEM benannt: `.block`, `.block__element`, `.block--variante`
- [ ] Die Verschachtelung ist nirgends tiefer als drei Ebenen
- [ ] Jede Hover-Änderung blendet weich über
- [ ] Du hast CSS-Grid nur dort benutzt, wo Bootstrap kein Raster anbietet
- [ ] Du hast `css/style.css` kein einziges Mal von Hand bearbeitet

**Ergebnis**
- [ ] Bei 390 px Breite scrollt keine Seite seitlich
- [ ] Keine Fehler in der Browser-Konsole

---

## Wenn du schneller fertig bist

- Eine zweite Farbwelt anlegen: `$akzente` um einen Eintrag ergänzen und sehen,
  wie die Schleife von allein neue Klassen erzeugt
- Dark Mode über `data-bs-theme="dark"` und eigene Werte dafür
- Das Burger-Menü durch ein Offcanvas ersetzen
- Die Zahlen auf „Über uns" beim Scrollen hochzählen lassen
- Bootstrap per npm installieren und mit Sass selbst bauen, statt es vom CDN
  zu laden – dann kannst du `$primary` direkt setzen
