# Spickzettel: SCSS

Bootstrap steht im [Spickzettel des Hostel-Projekts](https://github.com/ahsumasearch-afk/bootstrap-uebungsprojekt/blob/main/SPICKZETTEL.md).
Hier geht es nur um SCSS.

## Warum überhaupt SCSS?

SCSS ist CSS mit ein paar Zusätzen. Jede gültige CSS-Datei ist auch gültiges
SCSS. Der Kompiler übersetzt es in normales CSS, das der Browser versteht.

In VS Code macht das die Erweiterung „Live Sass Compiler": einmal auf
**„Watch Sass"** klicken, dann entsteht `css/style.css` bei jedem Speichern neu.
Im Terminal wäre dasselbe:

```bash
sass --watch scss/style.scss css/style.css
```

## Variablen

```scss
$petrol: #14505c;
$radius: 14px;

.kasten {
  background-color: $petrol;
  border-radius: $radius;
}
```

Eine Farbe steht damit an genau einer Stelle. Ändert sie sich, änderst du eine
Zeile statt vierzig.

## Verschachtelung

```scss
.karte {
  padding: 1rem;

  .titel { font-size: 1.2rem; }   // wird zu .karte .titel

  &:hover { background: #eee; }   // wird zu .karte:hover
}
```

Das `&` steht für den Namen des Blocks, in dem du gerade bist.

> **Faustregel:** nie tiefer als drei Ebenen verschachteln. Sonst entstehen
> Selektoren wie `.a .b .c .d span`, die kaum noch zu überschreiben sind.

## BEM mit `&`

BEM heißt Block, Element, Modifier – ein Namensschema, das ohne
Verschachtelung im CSS auskommt:

```scss
.merkmal {                  // Block
  padding: 1.5rem;

  &__icon { width: 34px; }  // Element  -> .merkmal__icon
  &__titel { … }            // Element  -> .merkmal__titel
  &--gross { … }            // Variante -> .merkmal--gross
}
```

Im HTML steht dann:

```html
<article class="merkmal merkmal--gross">
  <img class="merkmal__icon" src="…" alt="">
  <h3 class="merkmal__titel">…</h3>
</article>
```

Der Vorteil: Jede Klasse sagt, wohin sie gehört, und alle sind gleich stark.

## Teildateien und `@use`

Dateien mit Unterstrich am Anfang (`_variablen.scss`) werden nicht einzeln
übersetzt, sondern nur eingebunden:

```scss
@use "variablen" as v;
@use "mixins" as m;

.held {
  color: v.$sand;
  @include m.ab("lg") { … }
}
```

Das `as v` ist ein Kürzel. Ohne Kürzel müsstest du `variablen.$sand` schreiben.
`@use` ersetzt das alte `@import`, das es bald nicht mehr gibt.

## Mixins

Ein Mixin ist ein Block aus Regeln mit einem Namen:

```scss
@mixin rand($farbe, $breite: 2px) {
  border: $breite solid $farbe;
  border-radius: $radius;
}

.kachel { @include rand($limette, 4px); }
.notiz  { @include rand($grau-hell); }        // $breite bleibt 2px
```

`$breite: 2px` ist ein Vorgabewert – wer nichts übergibt, bekommt ihn.

### Mixin mit `@content`

So baut man eigene Media Queries:

```scss
@mixin ab-breite($breite) {
  @media (min-width: $breite) {
    @content;                     // hier landet, was zwischen { } steht
  }
}

.held {
  min-height: 62vh;

  @include ab-breite(992px) {
    min-height: 78vh;
  }
}
```

Der Breakpoint steht dadurch **an** der Komponente und nicht irgendwo unten in
einem Media-Query-Block.

Schöner wird es, wenn du statt der Pixelzahl den Namen übergibst – `ab("lg")` –
und die Breite im Mixin aus der Map `$bp` holst. Wie man aus einer Map einen
Wert holt, steht im nächsten Abschnitt.

## Maps und Schleifen

```scss
$akzente: (
  "werkstatt": #14505c,
  "verleih":   #8ba617,
);

@each $name, $farbe in $akzente {
  .marke--#{$name} {
    color: $farbe;
  }
}
```

Daraus entstehen `.marke--werkstatt` und `.marke--verleih`. Kommt ein Eintrag
in die Map, entsteht die Klasse von allein.

Einen einzelnen Wert holst du mit `map.get()`. Dafür muss ganz oben in der Datei
`@use "sass:map";` stehen:

```scss
@use "sass:map";

$bp: ("md": 768px, "lg": 992px);

.beispiel {
  width: map.get($bp, "lg");    // 992px
}
```

Steht der Schlüssel nicht in der Map, kommt `null` heraus – ohne Fehlermeldung.
Mit `@if … @error "…"` kannst du dir eine schreiben.

Das `#{…}` heißt Interpolation: „setz hier den Wert ein". Man braucht es
überall dort, wo eine Variable nicht als Wert, sondern als **Text** gebraucht
wird – also in Klassennamen, in Eigenschaftsnamen und in CSS-Variablen:

```scss
.btn-primary {
  --bs-btn-bg: #{$petrol};   // ohne #{} käme hier Unsinn heraus
}
```

## Rechnen

```scss
@use "sass:math";

.spalte {
  width: math.div(100%, 3);     // 33.3333%
  padding: $abstand * 2;
}
```

Ein einfaches `/` zum Teilen gibt es nicht mehr, dafür `math.div()`.

## Verschachtelte Eigenschaften

```scss
.kasten {
  font: {
    family: $schrift;
    size: 1rem;
    weight: 700;
  }
}
```

Spart Tipparbeit, ist aber Geschmackssache.

## Die häufigsten Fehler

| Fehler | Was passiert | Lösung |
|---|---|---|
| `css/style.css` von Hand bearbeitet | Änderung ist beim nächsten Speichern weg | immer im SCSS arbeiten |
| `@use` steht nicht ganz oben | Fehlermeldung beim Übersetzen | `@use` gehört in die ersten Zeilen |
| Variable ohne Kürzel benutzt | „Undefined variable" | `v.$petrol` statt `$petrol` |
| `--bs-btn-bg: $petrol;` | Browser ignoriert die Zeile | `#{$petrol}` schreiben |
| Fünf Ebenen verschachtelt | riesige Selektoren im CSS | flach bleiben, BEM nutzen |
| Watch-Vorgang vergessen | nichts ändert sich im Browser | Terminal prüfen, läuft `--watch` noch? |

## Nachlesen

- [sass-lang.com – Dokumentation](https://sass-lang.com/documentation/)
- [getbootstrap.com 5.3](https://getbootstrap.com/docs/5.3/)
- [BEM kurz erklärt](https://getbem.com/naming/)
