# Alle Texte – und wo sie hingehören

Damit du nicht von den Screenshots abtippst: Hier steht jeder Text, nach Seite
und Abschnitt sortiert. Kopieren, in dein HTML setzen, fertig.

Die Reihenfolge ist auch die Reihenfolge auf der Seite – von oben nach unten.

---

# Auf jeder Seite

## Seitentitel `<title>`

| Datei | Titel |
|---|---|
| `index.html` | Nabe 7 – Fahrradwerkstatt und Verleih in Leipzig |
| `werkstatt.html` | Werkstatt und Preise – Nabe 7 Leipzig |
| `verleih.html` | Räder leihen – Nabe 7 Leipzig |
| `ueber-uns.html` | Über uns – Nabe 7 Leipzig |
| `kontakt.html` | Kontakt – Nabe 7 Leipzig |

## Kopf (steht schon in `index.html`)

Menü: Start · Werkstatt · Verleih · Über uns · Kontakt
Knopf rechts: **Termin anfragen** → `kontakt.html`

## Fuß (steht schon in `index.html`)

Unter dem Logo: Ein Übungsprojekt für HTML, SCSS und Bootstrap 5. Die Werkstatt ist erfunden.

| Spalte | Inhalt |
|---|---|
| Seiten | Start · Werkstatt · Verleih · Über uns · Kontakt |
| Werkstatt | Nabegasse 7 · 04229 Leipzig · 0341 123 45 67 |
| Folgen | zwei Icons: Instagram, Facebook |

Ganz unten: © 2026 Nabe 7 Fahrradwerkstatt

---

# Startseite – `index.html`

## 1. Held

- Pille: **Plagwitz · seit 2016**
- Überschrift `h1`, zwei Zeilen mit `<br>`:
  **Dein Rad läuft wieder.** / **Meistens schon übermorgen.**
- Absatz: Wir reparieren Stadträder, Lastenräder und E-Bikes – ohne Termin für die
  Kleinigkeiten, mit Kostenvoranschlag für alles andere. Und wenn es länger dauert,
  bekommst du ein Rad von uns.
- Knopf 1: **Leistungen und Preise** → `werkstatt.html`
- Knopf 2: **Rad leihen** → `verleih.html`

## 2. Markenleiste

- Kleine Zeile links: **Wir schrauben an**
- Liste: Gazelle · Shimano · Bosch eBike · Riese & Müller · Babboe · Brose

## 3. Merkmale (vier Kästen)

| Icon | Titel | Text |
|---|---|---|
| `schraubenschluessel.svg` | Reparatur | Von der Acht im Laufrad bis zur neuen Kette. |
| `zahnrad.svg` | Inspektion | Einmal im Jahr alles durchsehen, bevor etwas bricht. |
| `blitz.svg` | E-Bike-Service | Diagnose am Motor, Akkutest und Software. |
| `helm.svg` | Verleih | Stadtrad, Lastenrad oder E-Bike für einen Tag. |

## 4. Schritte

- Überzeile: **So läuft es ab**
- Überschrift `h2`: **Drei Schritte, keine Überraschungen**

| Nr. | Titel | Text |
|---|---|---|
| 1 | Rad vorbeibringen | Ohne Termin zwischen 9 und 18 Uhr. Wir schauen gemeinsam drauf und du erzählst, was dich stört. |
| 2 | Kostenvoranschlag | Spätestens am nächsten Tag bekommst du eine Nachricht mit Preis und Dauer. Erst danach schrauben wir. |
| 3 | Abholen und los | Wir erklären dir, was wir gemacht haben. Auf jede Reparatur gibt es ein Jahr Gewährleistung. |

## 5. Leistungen (Liste mit Preisen)

- Überzeile: **Preise**
- Überschrift `h2`: **Was am häufigsten drankommt**
- Knopf rechts: **Alle Preise ansehen** → `werkstatt.html`

Linke Spalte:

| Arbeit | Dauer | Preis |
|---|---|---|
| Schlauch wechseln, hinten | 20 Min. | 15 € |
| Bremsbeläge tauschen, pro Rad | 25 Min. | 18 € |
| Schaltung einstellen | 30 Min. | 22 € |
| Laufrad zentrieren | 40 Min. | 28 € |

Rechte Spalte:

| Arbeit | Dauer | Preis |
|---|---|---|
| Kleine Inspektion | 90 Min. | 55 € |
| Große Inspektion mit Lagerservice | 3 Std. | 119 € |
| E-Bike-Diagnose | 45 Min. | 39 € |
| Werkstattstunde für alles andere | 60 Min. | 58 € |

- Kleingedrucktes darunter: Alle Preise inklusive Mehrwertsteuer. Material wird getrennt berechnet.

## 6. Verleih-Vorschau (drei Cards)

- Überzeile: **Verleih**
- Überschrift `h2`: **Heute kein eigenes Rad dabei?**
- Knopf rechts: **Alle Räder und Preise** → `verleih.html`

| Bild | Titel | Text | Preis |
|---|---|---|---|
| `rad-stadt.jpg` | Stadtrad | Sieben Gänge, Korb und Licht. Für die Runde durch die Stadt. | 12 € / Tag |
| `rad-lasten.jpg` | Lastenrad | 80 Kilo Zuladung, Regenverdeck und zwei Gurte für Kinder. | 25 € / Tag |
| `rad-ebike.jpg` | E-Bike | Reichweite rund 90 Kilometer. Ladegerät kommt mit. | 29 € / Tag |

## 7. Galerie (Karussell)

- Überzeile: **Werkstatt**
- Überschrift `h2`: **Ein Blick zu uns herein**

| Bild | Bildunterschrift | `alt` |
|---|---|---|
| `galerie-1.jpg` | 140 Quadratmeter, sechs Arbeitsplätze | Blick von oben in die Werkstatt |
| `galerie-2.jpg` | Für jede Schraube das passende Werkzeug | Werkzeugwand mit Schlüsseln und Zangen |
| `galerie-3.jpg` | Zu zweit geht manches schneller | Zwei Mechanikerinnen an einem Rad |

- Für die Pfeile, nur für Screenreader: **Vorheriges Bild** / **Nächstes Bild**

## 8. Stimmen

- Überschrift `h2`: **Was Kundinnen und Kunden sagen**
- Jedes Zitat mit fünf Sternen darüber.

| Zitat | Name |
|---|---|
| „Kette gerissen, morgens hingebracht, nachmittags abgeholt. Preis war genau der, der angesagt war.“ | Katrin S. |
| „Mir wurde erklärt, warum die teure Reparatur sich bei dem Rad nicht lohnt. Das macht nicht jeder.“ | Mehmet B. |
| „Das Lastenrad war für den Umzug günstiger als jeder Transporter – und viel einfacher zu parken.“ | Jule und Tim |

## 9. Anfahrt

- Überzeile: **Anfahrt**
- Überschrift `h2`: **Mitten in Plagwitz**
- Absatz: Nabegasse 7, Straßenbahn 14 bis Nabegasse und dann zwei Minuten zu Fuß.
  Vor der Tür sind Radbügel, auch für Lastenräder.
- Öffnungszeiten als `dl`:

| | |
|---|---|
| Montag bis Freitag | 9 – 18 Uhr |
| Samstag | 10 – 14 Uhr |
| Sonntag | geschlossen |

- Knopf 1: **Kontakt und Anfahrt** → `kontakt.html`
- Knopf 2: **0341 123 45 67** → `tel:+493411234567`
- Bild links: `karte.svg`

## 10. Band

- Überschrift: **Winterdurchsicht jetzt buchen**
- Text: Bis Ende Februar prüfen wir Bremsen, Licht und Schaltung für 39 € statt 55 €.
- Knopf: **Termin anfragen** → `kontakt.html`

---

# Werkstatt und Preise – `werkstatt.html`

## 1. Seitenkopf

- Brotkrumen: Start / Werkstatt
- Überschrift `h1`: **Werkstatt und Preise**
- Absatz: Feste Preise für alles, was häufig vorkommt. Alles andere nach Aufwand – vorher abgesprochen.

## 2. Drei Blöcke aus Bild und Text

**Block 1** – Bild `werkstatt-inspektion.jpg` links

- Überzeile: **Inspektion**
- Überschrift `h2`: **Einmal im Jahr alles durchsehen**
- Absatz: Bremsen, Schaltung, Lager, Speichenspannung, Licht und Reifen. Wir stellen ein,
  was sich einstellen lässt, und sagen dir, was in den nächsten Monaten fällig wird.
- Häkchenliste: 24 Prüfpunkte, schriftlich festgehalten · Kleinteile bis 10 € ohne Rückfrage
  ersetzt · Dauert rund 90 Minuten
- Knopf: **Termin anfragen**

**Block 2** – Bild `werkstatt-laufrad.jpg`, ab `lg` **rechts**

- Überzeile: **Laufräder**
- Überschrift `h2`: **Zentrieren statt wegwerfen**
- Absatz: Eine Acht im Laufrad ist selten ein Grund für ein neues Rad. Wir spannen die
  Speichen nach, tauschen gebrochene einzeln und bauen bei Bedarf eine neue Felge ein.
- Häkchenliste: Zentrieren meist am selben Tag · Neue Laufräder auch von Hand eingespeicht ·
  Auch für Anhänger und Lastenräder
- Knopf: **Termin anfragen**

**Block 3** – Bild `werkstatt-ebike.jpg` links

- Überzeile: **E-Bike**
- Überschrift `h2`: **Diagnose für Motor und Akku**
- Absatz: Wir lesen die Fehlerspeicher von Bosch, Shimano und Brose aus, messen die
  Restkapazität des Akkus und spielen Software-Aktualisierungen auf.
- Hinweiskasten mit Blitz-Icon: Akkus öffnen wir nicht. Bei einem Defekt vermitteln wir
  an eine zertifizierte Werkstatt weiter.
- Knopf: **Termin anfragen**

## 3. Preistabelle

- Überschrift `h2`: **Was die häufigsten Arbeiten kosten**
- `caption` unter der Tabelle: Alle Preise inklusive Mehrwertsteuer. Material wird getrennt berechnet.
- Kopfzeile: Arbeit | Dauer | Preis

| Arbeit | Dauer | Preis |
|---|---|---|
| Schlauch wechseln, hinten | 20 Min. | 15 € |
| Bremsbeläge tauschen, pro Rad | 25 Min. | 18 € |
| Schaltung einstellen | 30 Min. | 22 € |
| Laufrad zentrieren | 40 Min. | 28 € |
| Kleine Inspektion | 90 Min. | 55 € |
| Große Inspektion mit Lagerservice | 3 Std. | 119 € |
| E-Bike-Diagnose | 45 Min. | 39 € |

- Satz darunter: Werkstattstunde für alles, was nicht in der Liste steht: 58 €.

## 4. Häufige Fragen (Akkordeon)

- Überschrift `h2`: **Häufige Fragen**

**Brauche ich einen Termin?**
Für Kleinigkeiten wie einen platten Reifen nicht – komm einfach vorbei. Für Inspektionen
und alles, was länger dauert, melde dich besser vorher. Dann steht dein Rad nicht tagelang bei uns.

**Repariert ihr auch Räder, die ihr nicht verkauft habt?**
Ja, wir verkaufen überhaupt keine neuen Räder. Zu uns kommt jedes Rad, egal woher –
vom 30 Jahre alten Stadtrad bis zum Lastenrad mit Mittelmotor.

**Was kostet ein Kostenvoranschlag?**
Nichts. Wir schauen uns das Rad an und melden uns mit Preis und Dauer. Erst wenn
du zustimmst, fangen wir an.

**Bekomme ich ein Ersatzrad?**
Wenn die Reparatur länger als zwei Tage dauert, stellen wir dir ein Stadtrad
kostenlos zur Verfügung – solange eines da ist.

## 5. Modal (öffnet sich über die drei Knöpfe)

- Titel: **Termin anfragen**
- Zeile: Gewählte Leistung: **–** (wird per JavaScript ersetzt)
- Absatz: Schreib uns kurz, um welches Rad es geht und wann du Zeit hast.
  Wir melden uns am selben Tag zurück.
- Knöpfe: **Abbrechen** · **Zum Kontaktformular**

---

# Räder leihen – `verleih.html`

## 1. Seitenkopf

- Brotkrumen: Start / Verleih
- Überschrift `h1`: **Räder leihen**
- Absatz: Drei Sorten, alle mit Schloss und Licht. Abholung ab 9 Uhr, Rückgabe bis 18 Uhr.

## 2. Drei Cards

**Stadtrad** · Abzeichen grün: 6 Stück da · Bild `rad-stadt.jpg`
Sieben Gänge, Nabendynamo, Korb vorn. Rahmenhöhen 48 bis 58.
Liste: Faltschloss inklusive (`schloss.svg`) · Helm auf Wunsch (`helm.svg`)
Preis: 12 € / Tag

**Lastenrad** · Abzeichen gelb: 2 Stück da · Bild `rad-lasten.jpg`
80 Kilo Zuladung, Regenverdeck, zwei Sitzgurte für Kinder.
Liste: Rahmenschloss und Kette (`schloss.svg`) · Einweisung vor der ersten Fahrt (`uhr.svg`)
Preis: 25 € / Tag

**E-Bike** · Abzeichen grün: 4 Stück da · Bild `rad-ebike.jpg`
Mittelmotor, rund 90 Kilometer Reichweite, Ladegerät kommt mit.
Liste: Voll geladen übergeben (`blitz.svg`) · Faltschloss inklusive (`schloss.svg`)
Preis: 29 € / Tag

## 3. Preise in zwei Reitern

- Überschrift `h2`: **Preise nach Dauer**
- Reiter: **Tagespreise** / **Wochenpreise**

Tagespreise:

| Rad | Halber Tag | Ganzer Tag |
|---|---|---|
| Stadtrad | 8 € | 12 € |
| Lastenrad | 16 € | 25 € |
| E-Bike | 19 € | 29 € |

Wochenpreise:

| Rad | Drei Tage | Sieben Tage |
|---|---|---|
| Stadtrad | 30 € | 60 € |
| Lastenrad | 65 € | 130 € |
| E-Bike | 75 € | 150 € |

- Hinweis als Alert mit Häkchen-Icon: **Pfand:** 50 € in bar oder per Karte, dazu ein
  Ausweis. Beides bekommst du bei der Rückgabe zurück.

## 4. Band

- Überschrift: **Rad für morgen reservieren**
- Text: Sag uns kurz Bescheid, dann steht es ab 9 Uhr bereit.
- Knopf: **Rad reservieren** → `kontakt.html`

---

# Über uns – `ueber-uns.html`

## 1. Seitenkopf

- Brotkrumen: Start / Über uns
- Überschrift `h1`: **Drei Leute, eine Werkstatt**
- Absatz: Wir schrauben seit 2016 in Plagwitz – und fahren selbst jeden Tag Rad.

## 2. Geschichte mit Zeitleiste

- Bild links: `werkstatt-innen.jpg`
- Überzeile: **Wie es anfing**
- Überschrift `h2`: **Aus einer Garage wurden 140 Quadratmeter**
- Absatz: Angefangen hat alles mit einer Garage, zwei Montageständern und der Idee,
  Räder zu reparieren statt zu verkaufen. Heute stehen bei uns sechs Arbeitsplätze,
  ein Zentrierständer und eine Diagnosestation für E-Bikes.

| Jahr | Text |
|---|---|
| 2016 | Mira repariert Räder in einer Garage in der Nabegasse. Werkzeug: geliehen. |
| 2019 | Umzug in den Laden nebenan. Jon kommt dazu, der Verleih startet mit vier Rädern. |
| 2022 | Ela übernimmt Beratung und Verleih. Die erste E-Bike-Diagnosestation wird aufgebaut. |
| 2026 | Zwölf Leihräder, rund 1 400 Reparaturen im Jahr – und immer noch kein Neuradverkauf. |

## 3. Zahlenband

| Zahl | Darunter |
|---|---|
| 1 400 | Reparaturen im Jahr |
| 12 | Räder im Verleih |
| 10 | Jahre in Plagwitz |
| 0 | verkaufte Neuräder |

## 4. Team

- Überschrift `h2`: **Wer bei uns schraubt**

| Bild | Name | Rolle | Text |
|---|---|---|---|
| `team-mira.jpg` | Mira | Werkstattleitung | Zweiradmechanikermeisterin, baut Laufräder von Hand ein und mag alte Dreigangnaben. |
| `team-jon.jpg` | Jon | Zweiradmechaniker | Kümmert sich um Motoren, Akkus und alles, was einen Fehlerspeicher hat. |
| `team-ela.jpg` | Ela | Beratung und Verleih | Erklärt geduldig, warum sich die teure Reparatur manchmal nicht lohnt. |

## 5. Band

- Überschrift: **Lust, bei uns zu schrauben?**
- Text: Wir suchen ab Sommer Verstärkung für die Werkstatt – gern auch Quereinsteigerinnen.
- Knopf: **Schreib uns** → `kontakt.html`

---

# Kontakt – `kontakt.html`

## 1. Seitenkopf

- Brotkrumen: Start / Kontakt
- Überschrift `h1`: **Kontakt und Anfahrt**
- Absatz: Ruf an, komm vorbei oder schreib uns – wir antworten meistens am selben Tag.

## 2. Linke Spalte

- Überschrift `h2`: **So erreichst du uns**

| Icon | Titel | Text |
|---|---|---|
| `standort.svg` | Werkstatt | Nabegasse 7 / 04229 Leipzig-Plagwitz |
| `telefon.svg` | Telefon | 0341 123 45 67 (Link `tel:+493411234567`) |
| `mail.svg` | E-Mail | hallo@nabe7.de (Link `mailto:`) |
| `uhr.svg` | Öffnungszeiten | Mo–Fr 9–18 Uhr / Sa 10–14 Uhr |

- Darunter `karte.svg`, und als Bildunterschrift:
  Straßenbahn 14 bis Nabegasse, danach zwei Minuten zu Fuß. Vor der Tür sind Radbügel.

## 3. Formular (rechte Spalte)

- Überschrift `h2`: **Anfrage senden**

| Feld | Beschriftung | Fehlermeldung |
|---|---|---|
| Text, Pflicht | Name | Bitte trag deinen Namen ein. |
| E-Mail, Pflicht | E-Mail | Diese Adresse sieht nicht richtig aus. |
| Auswahl, Pflicht | Anliegen | Wobei können wir helfen? |
| Datum | Wunschtag | – |
| Text | Um welches Rad geht es? | – |
| Textfeld | Nachricht | – |
| Haken, Pflicht | Meine Angaben dürfen gespeichert werden, damit ihr antworten könnt. | Ohne Einverständnis dürfen wir nicht antworten. |

- Auswahlmöglichkeiten beim Anliegen: Bitte auswählen … · Reparatur · Inspektion ·
  E-Bike-Diagnose · Rad leihen
- Knopf: **Anfrage senden**, daneben: Antwort meistens am selben Tag.
- Meldung nach dem Absenden: Danke! Deine Anfrage ist da – natürlich nur zur Übung,
  dieses Formular verschickt nichts.
