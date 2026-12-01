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

Alle Karten sind gleich hoch. Lange Texte lassen sich innerhalb der Karte mit Mausrad, Trackpad oder einer Wischbewegung scrollen. Probiere die lange Rückseite der ersten Karte und die lange Vorderseite der dritten Karte aus.

<div class="fh-flipcard-grid">

<details class="fh-flipcard">
<summary>
<span class="fh-flipcard-inner">
<span class="fh-flipcard-front">Woran erkennt ihr gute Teamarbeit?</span>
<span class="fh-flipcard-back"><strong>Gute Teamarbeit im Alltag</strong><br><br>Gute Teamarbeit erkennt ihr an klaren Zielen, offener Kommunikation und gemeinsam getragener Verantwortung. Zu Beginn eines Vorhabens sollte jede Person wissen, welches Ergebnis angestrebt wird und welchen Beitrag sie dazu leisten kann. Klärt gemeinsam, welche Aufgaben zuerst erledigt werden müssen, wer Entscheidungen trifft und wann ihr euch wieder abstimmt.<br><br>Während der Zusammenarbeit hilft es, Fragen früh zu stellen und unterschiedliche Sichtweisen einzubeziehen. Macht Fortschritte sichtbar und sprecht Hindernisse an, bevor daraus größere Probleme entstehen. Ein kurzer regelmäßiger Austausch kann dafür ausreichen. Wichtig ist, dass alle Beteiligten Gelegenheit haben, ihre Beobachtungen und Vorschläge einzubringen.<br><br>Auch Rückmeldungen gehören dazu. Beschreibt möglichst konkret, was gut funktioniert hat und was ihr beim nächsten Mal anders machen möchtet. Bezieht euch dabei auf beobachtbare Situationen und gemeinsame Ziele. So entstehen Vereinbarungen, die im Arbeitsalltag tatsächlich überprüft werden können.<br><br>Zum Abschluss reflektiert das Team nicht nur das Ergebnis, sondern auch den Weg dorthin. Welche Absprachen waren hilfreich? Wo fehlten Informationen? Welche Aufgaben sollten künftig anders verteilt werden? Haltet die wichtigsten Erkenntnisse fest und wählt eine konkrete Verbesserung für das nächste gemeinsame Vorhaben.<br><br><strong>Ende des Beispiels:</strong> Die Karte ist trotz des langen Textes genauso hoch wie ihre Nachbarkarten. Klicke auf das Umschalt-Symbol, um wieder die Vorderseite zu sehen.</span>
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
<span class="fh-flipcard-front"><strong>Auch ein Bild kann eine Antwort sein.</strong><br><br>Diese Vorderseite enthält bewusst mehr Text, damit du das Scrollen vor dem Umdrehen ausprobieren kannst. Die Höhe der Karte bleibt dabei unverändert und entspricht der Höhe aller anderen Karten im Raster.<br><br>Denke an eine Situation, in der mehrere Personen unterschiedliche Ideen zu einer gemeinsamen Aufgabe beigetragen haben. Wie wurden diese Vorschläge gesammelt? Was hat geholfen, Gemeinsamkeiten zu erkennen? Wo war eine weitere Abstimmung nötig?<br><br>Scrolle innerhalb dieser Karte bis zum Ende. Die benachbarten Karten behalten dabei ihre Position. Das Umschalt-Symbol oben rechts bleibt erreichbar, auch wenn du bereits weiter unten im Text bist.<br><br><strong>Ende der Vorderseite:</strong> Drehe die Karte jetzt um. Auf der Rückseite siehst du ein Bild als möglichen Ausgangspunkt für ein Gespräch über unterschiedliche Perspektiven.</span>
<span class="fh-flipcard-back fh-flipcard-image"><img src="preview-assets/module.svg" alt="Abstraktes Muster aus hellgrünen und dunkelgrünen Flächen mit weißem Kreis"></span>
</span>
<span class="fh-flipcard-icon" aria-hidden="true">⟳</span>
</summary>
</details>

</div>

**Verwendete Klassen:** `fh-flipcard` gestaltet eine einzelne Karte, `fh-flipcard-grid` ordnet mehrere Karten nebeneinander und auf schmalen Bildschirmen untereinander an. `fh-flipcard-inner` enthält die beiden Seiten `fh-flipcard-front` und `fh-flipcard-back`. `fh-flipcard-icon` zeigt das Umschalt-Symbol oben rechts.

**Text oder Bild:** Ergänze für eine Bildseite die Klasse `fh-flipcard-image` an der Vorder- oder Rückseite und ersetze den Text durch ein `<img>` mit Bildpfad und aussagekräftigem `alt`-Text. Beide Seiten können unabhängig voneinander Text oder Bild enthalten, auch Bild–Bild ist möglich. Bilder füllen die Seite aus und werden bei Bedarf zugeschnitten. Das Raster gibt allen Karten dieselbe Höhe von `32rem`. Längere Texte werden auf Vorder- und Rückseite innerhalb dieser Fläche scrollbar. Die Höhe lässt sich für das gesamte Raster über die CSS-Variable `--fh-flipcard-height` anpassen.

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
