<!--
author: CSS-Test
language: de
icon: https://upload.wikimedia.org/wikipedia/de/e/ee/Fraunhofer-Gesellschaft_2009_logo.svg
link: ./fraunhofer-liastyle-V2.css
-->

# CSS-Vorschau

Dieser Testkurs lädt **fraunhofer-liastyle-V2.css direkt aus deinem lokalen Projekt**. Bearbeite das CSS und speichere die Datei, um die Änderungen in der Vorschau zu sehen.

**Verwendete Klasse: `fh-box`** — Weiße Infobox mit grünem Balken links, zum Beispiel für Lernziele oder wichtige Inhalte.

<div class="fh-box">

**Prüfe deine Änderungen**

Gehe die Abschnitte über die LiaScript-Navigation durch. Prüfe auch Hover, Tastaturfokus und eine schmale Fensterbreite. Die Darstellungsmodi kannst du in LiaScript wechseln.

</div>

**Verwendete Klasse: `fh-note`** — Weißer Hinweis mit dünnem grauem Rahmen, zum Beispiel für Voraussetzungen.

<div class="fh-note">

Für einen Vergleich mit V1 ändere oben im Metadatenkommentar die Zeile `link:` auf `./fraunhofer-liastyle-V1.css`.

</div>

## Typografie

**Automatische Gestaltung ohne eigene `fh-`-Klasse:** Überschriften, Absätze, Listen, Links, Zitate, Tabellen und Code erhalten ihr Aussehen durch die allgemeinen CSS-Regeln. LiaScript-Klassen wie `lia-h1`, `lia-p`, `lia-list`, `lia-link`, `lia-quote` und `lia-code` werden ebenfalls berücksichtigt; du musst sie hier nicht selbst setzen.

Ein normaler Absatz mit **fetter Schrift**, *kursiver Schrift*, einem [Link zur LiaScript-Dokumentation](https://liascript.github.io/) und `Inline-Code`. Dieser etwas längere Text hilft dabei, Zeilenhöhe, Zeilenlänge und Abstände im tatsächlichen Kurslayout einzuschätzen.

<section>

### Zwischenüberschrift H3

Ein kurzer Absatz unter einer Zwischenüberschrift.

#### Zwischenüberschrift H4

##### Zwischenüberschrift H5

###### Zwischenüberschrift H6

</section>

- Grundlagen verstehen
- Ein Beispiel bearbeiten
- Das Ergebnis reflektieren

1. Ausgangslage beschreiben
2. Vorgehen festlegen
3. Ergebnis prüfen

> Wissen wird besonders nützlich, wenn wir es in der Praxis anwenden.

---

| Baustein | Zweck | Status |
| --- | --- | --- |
| Infobox | Lernziele hervorheben | Bereit |
| Akkordeon | Zusatzwissen aufklappen | Bereit |
| Kachel | Module verlinken | Bereit |

```css
:root {
  --fh-green: #179c7d;
  --fh-font: Arial, Helvetica, sans-serif;
}
```

## Boxen und Karten

**Verwendete Klasse: `fh-box`** — Weiße Infobox mit grünem Balken links, zum Beispiel für Lernziele oder wichtige Inhalte.

<div class="fh-box">

**Lernziel**

Nach diesem Modul kannst du die wichtigsten Begriffe erklären.

- Grundbegriffe nennen
- Ein eigenes Beispiel formulieren

</div>

**Verwendete Klasse: `fh-box-soft`** — Infobox mit zartgrünem Hintergrund und grünem Balken links, hier für einen Tipp.

<div class="fh-box-soft">

**Tipp:** Notiere deine Beobachtungen, bevor du die Musterlösung öffnest.

</div>

**Verwendete Klasse: `fh-note`** — Weißer Hinweis mit dünnem grauem Rahmen, zum Beispiel für Voraussetzungen.

<div class="fh-note">

**Voraussetzung:** Für die Übung benötigst du nur deinen Browser.

</div>

**Verwendete Klasse: `fh-card`** — Inhaltskarte mit hellem Rahmen und Innenabstand. Die Überschrift beginnt ohne zusätzlichen oberen Abstand.

<div class="fh-card">

<h3>Praxisauftrag</h3>

Beschreibe einen Prozess aus deinem Arbeitsalltag in drei Schritten.

1. Ausgangssituation benennen.
2. Vorgehen erläutern.
3. Ergebnis reflektieren.

</div>

**Verwendete Klasse: `fh-button`** — Ein Link als grüner Button mit weißer Schrift; beim Darüberfahren wird er dunkler. Das Linkziel steht in `href`.

<a class="fh-button" href="#Interaktion">Zur Übung</a>

## Akkordeons

**Verwendete Klassen:** `fh-accordion` gestaltet das aufklappbare `<details>`-Element mit Trennlinien und kräftigem Titel im `<summary>`. `fh-accordion-content` gibt dem Inhalt Abstand und rückt ihn auf breiten Bildschirmen ein. Beim zweiten Beispiel sorgt das HTML-Attribut `open` dafür, dass es anfangs geöffnet ist; dafür ist keine zusätzliche CSS-Klasse nötig.

<details class="fh-accordion">

<summary>Wie läuft die Weiterbildung ab?</summary>

<div class="fh-accordion-content">

Die Weiterbildung kombiniert **Selbstlernphasen** und gemeinsame Übungen.

- Bearbeite zuerst die Einführung.
- Wende das Gelernte im Praxisbeispiel an.

</div>

</details>

<details class="fh-accordion" open>

<summary>Dieser Abschnitt beginnt geöffnet</summary>

<div class="fh-accordion-content">

Prüfe den Abstand zum Titel, die Schriftgröße und die Trennlinien. Klappe beide Akkordeons auf und zu.

</div>

</details>

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Curabitur pretium tincidunt lacus, vitae facilisis sapien consequat vel. Integer nec odio praesent libero, sed cursus ante dapibus diam. Nulla quis sem at nibh elementum imperdiet. Duis sagittis ipsum vitae justo.

## Kacheln

**Verwendete Klassen:**

- `fh-card-grid`: ordnet die Kacheln in einem anpassungsfähigen Raster an; auf schmalen Bildschirmen stehen sie untereinander.
- `fh-tile`: macht den gesamten Link zur Kachel mit Rahmen, Hover-Effekt und automatisch ergänztem Text „Mehr erfahren →“.
- `fh-tile-no-image`: ergänzt `fh-tile` bei Modul 2 und 3 für die kompaktere Variante ohne Bild.
- `fh-tile-content`: umschließt die Texte und setzt deren Innenabstände.
- `fh-tile-label`: gestaltet die kleine grüne Modulbezeichnung in Großbuchstaben.
- `fh-tile-text`: gestaltet die Kurzbeschreibung. Der Titel im `<strong>` und das `<img>` erhalten ihr Aussehen innerhalb von `fh-tile` automatisch.

<div class="fh-card-grid">

<a class="fh-tile" href="#Typografie">
<img src="preview-assets/module.svg" alt="Abstraktes grünes Muster">
<div class="fh-tile-content">
<span class="fh-tile-label">Modul 1</span>
<strong>Grundlagen</strong>
<span class="fh-tile-text">Typografie, Listen und Tabellen im Kurslayout prüfen.</span>
</div>
</a>

<a class="fh-tile fh-tile-no-image" href="#Boxen-und-Karten">
<div class="fh-tile-content">
<span class="fh-tile-label">Modul 2</span>
<strong>Inhalte gestalten</strong>
<span class="fh-tile-text">Eine Kachel ohne Bild mit etwas längerem Beschreibungstext, um den Umbruch und die Höhe zu vergleichen.</span>
</div>
</a>

<a class="fh-tile fh-tile-no-image" href="#Interaktion">
<div class="fh-tile-content">
<span class="fh-tile-label">Modul 3</span>
<strong>Praxis</strong>
<span class="fh-tile-text">Quiz und Eingabefelder ausprobieren.</span>
</div>
</a>

</div>

## Flipcards

Klicke auf eine Karte, um die Rückseite zu sehen. Ein weiterer Klick zeigt wieder die Vorderseite. Mit der Tastatur: Karte über **Tab** auswählen und mit **Enter** oder **Leertaste** umdrehen.

<div class="fh-flipcard-grid">

<details class="fh-flipcard">
<summary>
<span class="fh-flipcard-inner">
<span class="fh-flipcard-front">Woran erkennt ihr gute Teamarbeit?</span>
<span class="fh-flipcard-back">An klaren Zielen, offener Kommunikation und gemeinsam getragener Verantwortung.</span>
</span>
<span class="fh-flipcard-icon" aria-hidden="true">⟳</span>
</summary>
</details>

<details class="fh-flipcard">
<summary>
<span class="fh-flipcard-inner">
<span class="fh-flipcard-front fh-flipcard-image"><img src="preview-assets/module.svg" alt="Grüne Flächen und ein weißer Kreis als gemeinsames Muster"></span>
<span class="fh-flipcard-back">Verschiedene Perspektiven ergänzen sich – wie die Formen in diesem Bild.</span>
</span>
<span class="fh-flipcard-icon" aria-hidden="true">⟳</span>
</summary>
</details>

<details class="fh-flipcard">
<summary>
<span class="fh-flipcard-inner">
<span class="fh-flipcard-front">Auch ein Bild kann eine Antwort sein. Drehe diese Karte um.</span>
<span class="fh-flipcard-back fh-flipcard-image"><img src="preview-assets/module.svg" alt="Abstraktes Muster aus hellgrünen und dunkelgrünen Flächen mit weißem Kreis"></span>
</span>
<span class="fh-flipcard-icon" aria-hidden="true">⟳</span>
</summary>
</details>

</div>

**Verwendete Klassen:** `fh-flipcard` gestaltet eine einzelne Karte, `fh-flipcard-grid` ordnet mehrere Karten nebeneinander und auf schmalen Bildschirmen untereinander an. `fh-flipcard-inner` enthält die beiden Seiten `fh-flipcard-front` und `fh-flipcard-back`. `fh-flipcard-icon` zeigt das Umschalt-Symbol oben rechts.

**Text oder Bild:** Ergänze für eine Bildseite die Klasse `fh-flipcard-image` an der Vorder- oder Rückseite und ersetze den Text durch ein `<img>` mit Bildpfad und aussagekräftigem `alt`-Text. Beide Seiten können unabhängig voneinander Text oder Bild enthalten, auch Bild–Bild ist möglich. Bilder füllen die Seite aus und werden bei Bedarf zugeschnitten. Längere Texte vergrößern die Karte, ohne beim Umdrehen die Höhe zu ändern.

## Hero

**Verwendete Klassen:** `fh-hero` gestaltet den Einstiegsbereich mit Abständen und einer H1-, H2- oder H3-Überschrift in der jeweiligen Markdown-Größe. H1, H2 und H3 werden stufenweise kleiner und haben alle einen schwarzen Strich darunter. `fh-button` gestaltet darin den Link „Jetzt ausprobieren“ als grünen Button.

<div class="fh-hero">

<h1>Wissen in die Praxis übertragen</h1>

Entdecke die Grundlagen und erprobe sie an einer konkreten Aufgabe.

<a class="fh-button" href="#Interaktion">Jetzt ausprobieren</a>

</div>

<div class="fh-hero">

<h2>Formulierungsübung</h2>

Formuliere eine passende Antwort.

</div>

<div class="fh-hero">

<h3>Einzelne Formulierungen verbessern</h3>

Überarbeite die folgenden Beispiele.

</div>

## Interaktion

**Verwendete Klasse: `fh-question`** — Macht den Fragetext fett und gibt ihm oben Abstand. Sie wird mit dem LiaScript-Kommentar `<!-- class="fh-question" -->` direkt vor dem Frageabsatz zugewiesen. Die Quizfunktion entsteht durch die LiaScript-Quizsyntax; Eingabefelder und die von LiaScript verwendeten Klassen `lia-input` und `lia-quiz` werden durch allgemeine CSS-Regeln gestaltet.

Hier werden echte LiaScript-Quizze verwendet. Prüfe die Eingabefelder, Auswahlzustände, Buttons und Rückmeldungen mit richtigen und falschen Antworten.

<!-- class="fh-question" -->
Welche Farbe ist im Stylesheet als Akzent vorgesehen?

[( )] Blau
[(X)] Grün
[( )] Orange

<!-- class="fh-question" -->
Welche Bausteine sind im Stylesheet vorhanden?

[[X]] Akkordeon
[[X]] Infobox
[[ ]] Videokonferenz

<!-- class="fh-question" -->
Ergänze den Namen der Sprache: Lia____

[[Script]]

## Lange Inhalte

**Gestaltung in diesem Abschnitt:** `fh-box` hebt den langen Einleitungstext hervor. Tabelle und Codeblock verwenden die allgemeinen Regeln für `table`, `pre` und `code`, ohne zusätzliche Klassen.

**Verwendete Klasse: `fh-box`** — Weiße Infobox mit grünem Balken links, zum Beispiel für Lernziele oder wichtige Inhalte.

<div class="fh-box">

**Ein längerer Text zum Prüfen von Umbrüchen**

Wenn Inhalte mehr Platz benötigen, müssen Abstände und Zeilenumbrüche weiterhin gut lesbar bleiben. Dieser Abschnitt eignet sich besonders für die Vorschau in einem schmalen Browserfenster und für die Prüfung der Navigation bei längerem Inhalt.

</div>

| Element | Beschreibung mit längerem Text | Beispiel |
| --- | --- | --- |
| Navigation | Ein längerer Abschnittstitel soll auch bei geringer Breite gut lesbar bleiben. | Weiterbildung und Praxistransfer |
| Inhalt | Mehrere Sätze in einer Tabellenzelle zeigen, wie das Layout mit mehr Text umgeht. | Dokumentation und Reflexion |
| Code | Lange Bezeichner helfen beim Prüfen des horizontalen Platzbedarfs. | `fraunhofer-liastyle-V2.css` |

```text
Eine bewusst lange Codezeile zum Prüfen des horizontalen Scrollens: fraunhofer-liastyle-V2.css / Weiterbildung / Grundlagen / Praxistransfer / Reflexion / Dokumentation
```
