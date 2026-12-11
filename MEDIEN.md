# Medien & Icons – Übersicht

Die Fotos stammen von **Pexels**, die Icons aus dem Satz **Tabler Icons** – beides
kostenlos und auch kommerziell nutzbar. Logo und Karte sind selbst gezeichnete SVG.
Alle Dateien liegen in `start/img/` und `start/icons/` – fertig zum Einbinden.

Zum Anschauen im Browser: **[medien.html](medien.html)**
([online](https://ahsumasearch-afk.github.io/scss-uebungsprojekt/medien.html))

---

## Bilder – `img/`

| Datei | Zeigt | Größe | Gebraucht in |
|---|---|---|---|
| `logo.svg` | Logo, helle Schrift | 230 × 52 | Kopf und Fuß (dunkler Grund) |
| `logo-dunkel.svg` | Logo, dunkle Schrift | 230 × 52 | Favicon |
| `hero.jpg` | Werkstattszene mit Rad | 1600 × 900 | Held – als **CSS-Hintergrund**, nicht als `<img>` |
| `werkstatt-inspektion.jpg` | Mechaniker an der Schaltung | 1000 × 700 | Werkstatt, Block 1 |
| `werkstatt-laufrad.jpg` | Laufrad wird geprüft | 1000 × 700 | Werkstatt, Block 2 |
| `werkstatt-ebike.jpg` | Nahaufnahme eines E-Bikes | 1000 × 700 | Werkstatt, Block 3 |
| `rad-stadt.jpg` | Stadtrad | 1000 × 700 | Startseite und Verleih |
| `rad-lasten.jpg` | Lastenrad | 1000 × 700 | Startseite und Verleih |
| `rad-ebike.jpg` | E-Bike | 1000 × 700 | Startseite und Verleih |
| `galerie-1.jpg` | Werkstatt von oben | 1200 × 675 | Startseite, Karussell |
| `galerie-2.jpg` | Werkzeugwand | 1200 × 675 | Startseite, Karussell |
| `galerie-3.jpg` | Zwei beim Schrauben | 1200 × 675 | Startseite, Karussell |
| `team-mira.jpg` | Porträt Mira | 800 × 800 | Über uns |
| `team-jon.jpg` | Porträt Jon | 800 × 800 | Über uns |
| `team-ela.jpg` | Porträt Ela | 800 × 800 | Über uns |
| `werkstatt-innen.jpg` | Blick in die Werkstatt | 1000 × 700 | Über uns |
| `karte.svg` | Schematische Karte | 800 × 500 | Kontakt |

## Icons – `icons/`

Aus dem freien Satz [Tabler Icons](https://tabler.io/icons) (MIT-Lizenz), Zeichenfläche
24 × 24, Strichstärke 2. Die Farbe steckt **fest in der Datei** – bei einem `<img>`
kann CSS sie nicht ändern.

| Datei | Zeigt | Farbe | Gebraucht für |
|---|---|---|---|
| `schraubenschluessel.svg` | Schraubenschlüssel | petrol | Merkmal „Reparatur" |
| `zahnrad.svg` | Zahnrad | petrol | Merkmal „Inspektion" |
| `blitz.svg` | Blitz | petrol | E-Bike-Service, Hinweis |
| `helm.svg` | Helm | petrol | Merkmal „Verleih" |
| `reifen.svg` | Reifen | petrol | frei verwendbar |
| `schloss.svg` | Schloss | petrol | Ausstattung der Leihräder |
| `haken.svg` | Häkchen | petrol | Aufzählungen, Hinweis |
| `uhr.svg` | Uhr | petrol | Öffnungszeiten |
| `kalender.svg` | Kalender | petrol | frei verwendbar |
| `standort.svg` | Kartennadel | petrol | Adresse |
| `telefon.svg` | Hörer | petrol | Telefonnummer |
| `mail.svg` | Briefumschlag | petrol | E-Mail |
| `stern.svg` | Stern, gefüllt | gold | Bewertungen (5× je Zitat) |
| `instagram.svg` | Instagram | sand | Fuß |
| `facebook.svg` | Facebook | sand | Fuß |

---

## So bindest du sie ein

### Bild in einer Spalte
```html
<img src="img/werkstatt-laufrad.jpg" class="img-fluid rounded-4 shadow-sm"
     alt="Laufrad wird geprüft">
```
`img-fluid` nicht vergessen – ohne das sprengt ein 800 px breites Bild die Spalte.

### Bild in einer Card
```html
<img src="img/rad-stadt.jpg" class="card-img-top" alt="Stadtrad mit Korb">
```

### Bild im Karussell
```html
<div class="carousel-item active">
  <img src="img/galerie-1.jpg" class="d-block w-100" alt="Werkstatt von oben">
</div>
```

### Logo und Favicon
```html
<link rel="icon" href="img/logo-dunkel.svg">

<a class="navbar-brand kopf__marke" href="index.html">
  <img src="img/logo.svg" alt="Nabe 7 Fahrradwerkstatt">
</a>
```
Die Höhe setzt das SCSS über `.kopf__marke img`, nicht das HTML.

### Held-Hintergrund – im SCSS, nicht im HTML
```scss
.held {
  background-image: linear-gradient(rgba(v.$petrol-dunkel, .86),
                                    rgba(v.$petrol-dunkel, .66)),
                    url("../img/hero.jpg");
  background-size: cover;
  background-position: center;
}
```
Achte auf das `../` im Pfad: Die SCSS-Datei liegt in `scss/`, die fertige
CSS-Datei in `css/` – gerechnet wird ab der **CSS**-Datei.

### Icon neben Text
```html
<div class="kontaktzeile">
  <img class="kontaktzeile__icon" src="icons/standort.svg" alt="">
  <div>
    <h3 class="kontaktzeile__titel">Werkstatt</h3>
    <p class="kontaktzeile__text">Nabegasse 7<br>04229 Leipzig</p>
  </div>
</div>
```

### Fünf Sterne
```html
<div class="stimme__sterne">
  <img src="icons/stern.svg" alt="">
  <img src="icons/stern.svg" alt="">
  <img src="icons/stern.svg" alt="">
  <img src="icons/stern.svg" alt="">
  <img src="icons/stern.svg" alt="">
</div>
```

---

## Drei Stolperstellen

**1. Pfade.** Im HTML `src="img/bild.jpg"` ohne Schrägstrich am Anfang.
Im SCSS `url("../img/hero.jpg")` – der Pfad wird von `css/style.css` aus
gerechnet, nicht von `scss/style.scss`.

**2. Alt-Texte.** Jedes `<img>` braucht ein `alt`. Sagt das Bild etwas aus,
beschreib es. Steht daneben derselbe Text – also bei allen Icons hier –,
dann `alt=""`: leer, aber vorhanden.

**3. Icon-Farben.** Die Farbe steht in der SVG-Datei. Ein `color:` im CSS
ändert daran nichts, solange das Icon als `<img>` eingebunden ist. Deshalb
liegen die Social-Icons schon sandfarben und die Sterne schon golden vor.

## Herkunft und Lizenz

| Was | Woher | Lizenz |
|---|---|---|
| 14 Fotos | [pexels.com](https://www.pexels.com) | Pexels-Lizenz: kostenlos, auch kommerziell, kein Namensnennung nötig |
| 15 Icons | [Tabler Icons](https://tabler.io/icons) | MIT |
| Logo, Karte | selbst gezeichnet | frei verwendbar |

Die Fotos sind schon auf das richtige Seitenverhältnis zugeschnitten und als JPG
gespeichert. Du musst nichts mehr bearbeiten.

## Alles als ZIP

`medien.zip` enthält beide Ordner zum direkten Entpacken.
