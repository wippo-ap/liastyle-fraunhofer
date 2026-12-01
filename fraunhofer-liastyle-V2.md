# Autorenleitfaden für fraunhofer-liastyle-V2.css

Zielgruppe: KI-basierte Content-Autoren, die LiaScript-Kurse mit diesem Stylesheet erstellen. Maßgeblich ist die Datei `fraunhofer-liastyle-V2.css`, nicht das V1-Stylesheet. Abgleich mit der offiziellen LiaScript-Dokumentation: 07.10.2026.

Die Flipcard-Anleitung wurde am 01.12.2026 mit dem lokalen Stylesheet und den Beispielen in `preview.md` abgeglichen.

## 1. Grundregeln für den Content-Autor

- Schreibe gewöhnliche Inhalte als LiaScript-Markdown.
- Verwende für die unten beschriebenen Gestaltungselemente ausschließlich die vorhandenen `fh-*`-Klassen und ihre dokumentierte Struktur.
- Das Stylesheet definiert CSS-Klassen, keine neuen HTML-Tags, LiaScript-Makros oder Quiz-Funktionen. Schreibe beispielsweise `<details class="fh-accordion">`, niemals `<fh-accordion>` oder `@fh-accordion`.
- Verwende sprechende Titel, kurze Kacheltexte und tatsächlich vorhandene Linkziele und Bilddateien. Die Beispielpfade müssen zum Kurs passen.
- Erzeuge keine LiaScript-Navigation, Toolbar oder Quiz-Auswertung als eigenes HTML. Die `.lia-*`-Selektoren des CSS sind Styling-Ziele für den Interpreter; sie sind kein Katalog eigener Autorenbausteine.
- Ergänze keine Inline-Stile für Farben, Abstände oder Schriftgrößen. Das Stylesheet legt diese bereits fest.

## 2. Stylesheet einbinden

Ergänze `link:` im bestehenden Metadatenkommentar am Kursanfang. Bei gemeinsamer Ablage von CSS und Kursdatei:

```markdown
<!--
language: de
link: ./fraunhofer-liastyle-V2.css
-->

# Kurstitel

Einleitung zum Kurs.
```

Die CSS-Datei muss am referenzierten Ort erreichbar sein. Bei anderer Ablage den Pfad oder die URL anpassen. [LiaScript-Dokumentation: HTML und CSS-Einbindung](https://github.com/LiaScript/docs/blob/master/README.md#html)

## 3. Was bereits Standard ist

### 3.1 Direkt mit Markdown schreiben

Für diese Inhalte sind keine `fh-*`-Klassen erforderlich. Die Gestaltung greift automatisch auf die erzeugten HTML-Elemente.

| Inhalt | Schreibweise | Gestaltung im vorliegenden CSS |
| --- | --- | --- |
| Überschriften | `# Titel` bis `###### Titel` | Große schwarze Überschriften; H1 mit schwarzem Balken |
| Absatz | Text, getrennt durch Leerzeilen | Schwarzer Text in Arial/Helvetica |
| Hervorhebung | `**wichtig**`, `*betont*` | Normale Fettschrift/Kursivschrift |
| Aufzählung | `- Punkt` | Grüne Listenmarker |
| Nummerierte Liste | `1. Schritt` | Grüne Listenmarker |
| Link | `[Beschriftung](https://example.org)` | Grün, unterstrichen |
| Zitat | `> Zitat` | Weißer Hintergrund, grüner linker Rand |
| Trennlinie | `---` als eigener Block | Dünne graue Linie |
| Tabelle | Pipe-Tabelle mit Kopf- und Trennzeile | Grüne Kopfzeile, weiße Zellen, graue Rahmen |
| Inline-Code | Ein Wort zwischen einfachen Backticks | Monospace, grauer Hintergrund |
| Codeblock | Dreifache Backticks mit optionaler Sprache | Dunkler Hintergrund, Monospace |
| Bild | `![Beschreibung](bilder/beispiel.jpg)` | Keine eigene allgemeine Bildkomponente; Sondergestaltung innerhalb von Kacheln und Flipcards, dort `<img>` verwenden |

LiaScript-Überschriften mit `#` strukturieren Kursabschnitte. Lokale Zwischenüberschriften können in `<section>` oder `<article>` stehen. [LiaScript-Dokumentation: Struktur](https://github.com/LiaScript/docs/blob/master/README.md#structuring)

### 3.2 LiaScript-Funktionen, die nicht durch dieses CSS entstehen

Quiz, Umfragen, Multimedia, Formeln, Animationen und ausführbarer Code gehören zu LiaScript. Das CSS gestaltet unter anderem Eingabefelder und `.lia-quiz`; es implementiert deren Verhalten nicht. [Offizielle LiaScript-Dokumentation](https://github.com/LiaScript/docs/blob/master/README.md)

### 3.3 Standard-HTML und eigene Gestaltung unterscheiden

`<details>` mit `<summary>` ist bereits als Akkordeon nutzbar. Neu sind hier `.fh-accordion` und `.fh-accordion-content` als Gestaltung. [LiaScript-Dokumentation: Details & Summary](https://github.com/LiaScript/docs/blob/master/README.md#details--summary)

Ebenso sind `<div>`, `<a>`, `<span>`, `<strong>`, `<img>` und `<button>` Standard-HTML. Die unten beschriebenen Kombinationen mit `fh-*`-Klassen bilden die zusätzlichen Autorenbausteine.

Auch Flipcards verwenden `<details>` und `<summary>`. Bei ihnen stehen jedoch beide Kartenseiten **innerhalb** von `<summary>`, damit die gesamte Karte auf beiden Seiten anklickbar bleibt. Den geöffneten Zustand gestaltet das CSS als umgedrehte Karte; zusätzliches JavaScript ist nicht erforderlich.

## 4. HTML und Markdown kombinieren

LiaScript verarbeitet Markdown innerhalb von HTML. Trenne Markdown-Blöcke durch Leerzeilen; rücke sie nicht wie Code ein. `<lia-keep>` verhindert dort die Markdown-Verarbeitung. [LiaScript-Dokumentation: HTML](https://github.com/LiaScript/docs/blob/master/README.md#html)

Für einzelne Markdown-Blöcke stehen Klassenkommentare davor, für Inline-Elemente dahinter. [LiaScript-Dokumentation: Custom Styling](https://github.com/LiaScript/docs/blob/master/README.md#custom-styling)

```markdown
<!-- class="fh-box" -->
Ein einzelner **wichtiger Hinweis**.
```

Dieser Kommentar gestaltet nur den folgenden Block. Für mehrere Absätze den unten gezeigten HTML-Container verwenden.

## 5. Zusätzliche Autorenbausteine

### 5.1 Akkordeon: `.fh-accordion`

**Zweck:** Ergänzende Informationen, Erklärungen, FAQs oder Vertiefungen aufklappbar anbieten.

**Struktur:** `<details class="fh-accordion">` enthält zuerst `<summary>` als klickbaren Titel und danach `<div class="fh-accordion-content">` für den Inhalt. Der innere Container ist für Einrückung, Abstand und angepasste Textgrößen vorgesehen.

```markdown
<details class="fh-accordion">
<summary>Wie läuft die Weiterbildung ab?</summary>

<div class="fh-accordion-content">

Die Weiterbildung kombiniert **Selbstlernphasen** und gemeinsame Übungen.

- Bearbeite zuerst die Einführung.
- Wende das Gelernte anschließend im Praxisbeispiel an.

</div>
</details>
```

**Darstellung:** Obere graue Trennlinie, große schwarze Titelzeile, Pfeil nach rechts im geschlossenen und nach unten im geöffneten Zustand. Der letzte passende Geschwisterblock erhält zusätzlich eine untere Linie.

**Varianten und Regeln:**

- Mit `<details class="fh-accordion" open>` beginnt der Abschnitt geöffnet.
- Mehrere Akkordeons können direkt aufeinanderfolgen. Das CSS erzwingt keine gegenseitige Schließung.
- Schreibe die Pfeile nicht in den Titel; sie kommen automatisch aus dem CSS.
- Verwende das Akkordeon für Zusatzinformationen; zentrale Lernziele sollten direkt sichtbar bleiben.

### 5.2 Klickbare Kacheln: `.fh-card-grid` und `.fh-tile`

**Zweck:** Module, Themen oder weiterführende Angebote als anklickbare Übersicht darstellen.

**Vollständige Struktur:**

| Bestandteil | Element | Aufgabe |
| --- | --- | --- |
| Raster | `<div class="fh-card-grid">` | Ordnet mehrere Kacheln an |
| Kachel | `<a class="fh-tile" href="…">` | Macht die gesamte Kachel zum Link |
| Bild, optional | `<img src="…" alt="…">` | Bild am oberen Rand |
| Inhaltscontainer | `<div class="fh-tile-content">` | Innenabstand und vertikale Anordnung |
| Kurzlabel, optional | `<span class="fh-tile-label">` | Kleine grüne Großbuchstaben, z. B. Modulnummer |
| Titel | `<strong>` | Kräftiger Kacheltitel |
| Beschreibung | `<span class="fh-tile-text">` | Kleinerer grauer Beschreibungstext |
| Variante ohne Bild | zusätzliche Klasse `fh-tile-no-image` am Link | Reduzierte Mindesthöhe und angepasster Innenabstand |

```markdown
<div class="fh-card-grid">

<a class="fh-tile" href="#Einfuehrung">
<img src="bilder/einfuehrung.jpg" alt="Lernende bei einer gemeinsamen Übung">
<div class="fh-tile-content">
<span class="fh-tile-label">Modul 1</span>
<strong>Einführung</strong>
<span class="fh-tile-text">Lerne die Grundbegriffe anhand eines Praxisbeispiels kennen.</span>
</div>
</a>

<a class="fh-tile fh-tile-no-image" href="#Praxis">
<div class="fh-tile-content">
<span class="fh-tile-label">Modul 2</span>
<strong>Praxis</strong>
<span class="fh-tile-text">Übertrage das Gelernte auf eine eigene Aufgabe.</span>
</div>
</a>

</div>
```

Die Beispielziele setzen Kursabschnitte mit den Titeln `Einfuehrung` und `Praxis` voraus. LiaScript unterstützt Abschnittsnamen und Foliennummern als Linkziele; prüfe die Ziele im fertigen Kurs. [LiaScript-Dokumentation: Publishing](https://github.com/LiaScript/docs/blob/master/README.md#publishing)

**Darstellung und Regeln:**

- Das Raster passt die Spaltenzahl an die verfügbare Breite an. Bis 768 px wird es einspaltig.
- Bilder werden mit `object-fit: cover` zugeschnitten; wichtige Bildteile daher nicht direkt am Rand platzieren.
- Die Kachel hebt sich beim Überfahren leicht an und erhält einen grünen Rand sowie Schatten.
- „Mehr erfahren →“ wird automatisch unter dem Inhalt eingefügt. Diesen Text nicht zusätzlich schreiben; er lässt sich nicht über ein HTML-Attribut ändern.
- `.fh-tile-content` immer einsetzen. Das verkürzte Beispiel im CSS-Kommentar lässt diesen Container aus, obwohl dafür eigene Regeln existieren.
- Keine weiteren Links oder Buttons in den Kachellink verschachteln.
- Bei rein dekorativen Bildern `alt=""` verwenden; sonst den Bildinhalt knapp beschreiben.

### 5.3 Infobox: `.fh-box`

**Zweck:** Lernziele, Merksätze oder wichtige Informationen hervorheben.

**Darstellung:** Weißer Hintergrund und 8 px breiter grüner Rand links. Der letzte enthaltene Absatz hat keinen zusätzlichen unteren Abstand.

```markdown
<div class="fh-box">

**Lernziel**

Nach diesem Modul kannst du die wichtigsten Begriffe erklären und anwenden.

</div>
```

Die Box kann mehrere Absätze, Listen oder andere Inhalte enthalten. Für einen einzelnen Absatz genügt alternativ der Klassenkommentar aus Abschnitt 4.

### 5.4 Sanfte Infobox: `.fh-box-soft`

**Zweck:** Tipps oder begleitende Informationen mit einer zurückhaltenden Fläche hervorheben.

**Darstellung:** Transparenter grüner Hintergrund und derselbe grüne Rand links wie bei `.fh-box`.

```markdown
<div class="fh-box-soft">

**Tipp:** Halte deine Beobachtungen fest, bevor du die Musterlösung öffnest.

</div>
```

Die Klasse funktioniert eigenständig. Nicht mit `.fh-box` kombinieren; wähle eine der beiden Varianten.

### 5.5 Hinweisrahmen: `.fh-note`

**Zweck:** Organisatorische Angaben, Voraussetzungen oder kurze Randbemerkungen.

**Darstellung:** Weiße Fläche mit dünnem grauem Rahmen an allen Seiten.

```markdown
<div class="fh-note">

**Voraussetzung:** Für die Übung benötigst du den bereitgestellten Beispieldatensatz.

</div>
```

`.fh-note` funktioniert eigenständig und besitzt keine besondere Hinweis- oder Warnlogik.

### 5.6 Link im Button-Stil: `.fh-button`

**Zweck:** Eine sichtbare Handlungsaufforderung für Navigation oder Downloads.

**Darstellung:** Grüner rechteckiger Button mit weißer Fettschrift; bei Hover dunkler grün.

```html
<a class="fh-button" href="material/arbeitsblatt.pdf">Arbeitsblatt öffnen</a>
```

Alternativ als LiaScript-Link mit Klassenkommentar:

```markdown
[Arbeitsblatt öffnen](material/arbeitsblatt.pdf)<!-- class="fh-button" -->
```

Für Linkziele immer `<a>` beziehungsweise den Markdown-Link verwenden. `.fh-button` kann auch auf einem `<button type="button">` stehen, aber dessen Aktion muss separat implementiert werden. Die Klasse allein erzeugt keine Aktion. Auf echten Buttons gelten zusätzlich die globalen Button-Regeln des Stylesheets, etwa Mindestmaße und größere Schrift.

### 5.7 Hero-Bereich: `.fh-hero`

**Zweck:** Eine Einleitung mit besonders hervorgehobenem Haupttitel gestalten.

**Darstellung:** Grauer Hintergrund wie die Seite, zusätzlicher vertikaler Abstand und ein schwarzer Strich unter H1, H2 oder H3. Die H1 ist genauso groß wie eine normale Markdown-H1; H2 und H3 sind entsprechend kleiner. Das gilt auch auf kleinen Bildschirmen. Ein Bild oder eine besondere Spaltenanordnung ist nicht enthalten.

**Hero mit H1:**

```markdown
<div class="fh-hero">
<h1>Wissen in die Praxis übertragen</h1>

Entdecke die Grundlagen und erprobe sie an einer konkreten Aufgabe.

</div>
```

**Hero mit H2:**

```markdown
<div class="fh-hero">
<h2>Wissen in die Praxis übertragen</h2>

Entdecke die Grundlagen und erprobe sie an einer konkreten Aufgabe.

</div>
```

**Hero mit H3:**

```markdown
<div class="fh-hero">
<h3>Wissen in die Praxis übertragen</h3>

Entdecke die Grundlagen und erprobe sie an einer konkreten Aufgabe.

</div>
```

Der Container ergänzt den bereits vorhandenen Kursabschnitt. Wähle H1, H2 oder H3 passend zur Gliederung und vermeide einen doppelten sichtbaren Haupttitel. Alle drei Varianten verwenden die allgemeinen Schriftgrößen der jeweiligen Markdown-Überschrift und erhalten denselben schwarzen Strich.

### 5.8 Einfache Inhaltskarte: `.fh-card`

**Zweck:** Ein zusammengehöriges Inhaltsstück als nicht klickbare Karte absetzen, etwa ein Praxisbeispiel oder einen Arbeitsauftrag.

**Darstellung:** Weiße Fläche, dünner hellgrauer Rahmen, Innenabstand. Enthaltene H1-, H2- und H3-Überschriften haben keinen oberen Abstand; bei H1 entfällt der schwarze Balken.

```markdown
<div class="fh-card">
<h3>Praxisauftrag</h3>

Wähle einen Prozess aus deinem Arbeitsalltag und beschreibe ihn in drei Schritten.

1. Ausgangssituation benennen.
2. Vorgehen erläutern.
3. Ergebnis reflektieren.

</div>
```

Die Karte ist kein Link. Für eine komplett anklickbare Karte `.fh-tile` verwenden.

### 5.9 Flipcards: `.fh-flipcard`

**Zweck:** Eine Frage, einen Begriff oder ein Bild auf der Vorderseite zeigen und durch Umdrehen eine Antwort, Erklärung oder ein weiteres Bild aufdecken. Eine Flipcard ist keine bewertete Quizfrage.

**Struktur:** `<details class="fh-flipcard">` enthält ein `<summary>`, darin `fh-flipcard-inner` mit genau einer Vorder- und einer Rückseite. Das Umschalt-Symbol steht nach dem inneren Container, aber weiterhin innerhalb von `<summary>`.

| Bestandteil | Element oder Klasse | Aufgabe |
| --- | --- | --- |
| Raster, optional | `<div class="fh-flipcard-grid">` | Ordnet gleich hohe Karten je nach verfügbarer Breite in einer oder mehreren Spalten an |
| Karte | `<details class="fh-flipcard">` | Speichert den Umschaltzustand einer einzelnen Karte |
| Klickfläche | `<summary>` | Ermöglicht Klick, Tippen und Tastaturbedienung auf beiden Seiten |
| Drehbarer Container | `<span class="fh-flipcard-inner">` | Umschließt Vorder- und Rückseite |
| Vorderseite | `<span class="fh-flipcard-front">` | Anfangs sichtbarer Text oder Bildinhalt |
| Rückseite | `<span class="fh-flipcard-back">` | Nach dem Umdrehen sichtbarer Text oder Bildinhalt |
| Bildvariante | zusätzliche Klasse `fh-flipcard-image` an der jeweiligen Seite | Füllt die Seite mit dem enthaltenen `<img>` |
| Umschalt-Symbol | `<span class="fh-flipcard-icon" aria-hidden="true">⟳</span>` | Kennzeichnet die Aktion oben rechts; das Symbol muss im HTML enthalten sein |

**Kopierbares Beispiel: Text–Text und Bild–Text.** Ersetze den Bildpfad und den Alternativtext durch Angaben zu deinem eigenen Bild. Ohne den äußeren `fh-flipcard-grid`-Container lässt sich jedes `<details>` auch als einzelne Karte verwenden.

```html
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
<span class="fh-flipcard-front fh-flipcard-image"><img src="bilder/teamarbeit.jpg" alt="Ein Team sammelt gemeinsam Ideen an einer Pinnwand"></span>
<span class="fh-flipcard-back">Gemeinsam gesammelte Ideen machen unterschiedliche Perspektiven sichtbar.</span>
</span>
<span class="fh-flipcard-icon" aria-hidden="true">⟳</span>
</summary>
</details>

</div>
```

**Text–Bild oder Bild–Bild:** Ersetze die Rückseite einer Karte durch eine Bildseite. Die Vorderseite kann unabhängig davon Text oder ebenfalls ein Bild enthalten:

```html
<span class="fh-flipcard-back fh-flipcard-image"><img src="bilder/loesung.jpg" alt="Beschreibung der im Bild gezeigten Lösung"></span>
```

**Darstellung und Bedienung:**

- Textseiten haben eine weiße Fläche, einen grünen oberen Rand, einen dünnen grauen Rahmen und einen leichten Schatten. Bilder füllen ihre Seite ohne grünen oberen Rand aus.
- Alle Karten im Raster haben eine feste gemeinsame Höhe von standardmäßig `32rem`, auch bei mehreren Zeilen. Die CSS-Variable `--fh-flipcard-height` am Raster steuert diese Höhe. Einzelne Karten ohne Raster verwenden ebenfalls `32rem`.
- Langer Text wird auf Vorder- und Rückseite innerhalb der Karte scrollbar. Mit Mausrad, Trackpad oder Wischbewegung lässt sich der gesamte Text lesen, ohne die Karte zu vergrößern. Kurze Texte bleiben vertikal zentriert; lange Texte beginnen oben. Das Umschalt-Symbol bleibt beim Scrollen an seinem Platz.
- Ein Klick oder Tippen dreht die Karte um, ein weiterer zeigt wieder die Vorderseite. Mit **Tab** wird die Karte ausgewählt, mit **Enter** oder **Leertaste** umgedreht. Der Tastaturfokus erhält einen sichtbaren Rahmen.
- Jede Karte lässt sich unabhängig umdrehen. Mit `<details class="fh-flipcard" open>` wird zunächst die Rückseite angezeigt.
- Die jeweils andere Seite ist ausgeblendet, auch für Screenreader. Das rein dekorative Umschalt-Symbol erhält `aria-hidden="true"`.
- Bei der Systemeinstellung für reduzierte Bewegung entfällt die Dreh-Animation; das Umschalten funktioniert weiterhin.

**Regeln für den Content-Autor:**

- Beide Seiten müssen im selben `fh-flipcard-inner` und dieser innerhalb von `<summary>` bleiben. Die Rückseite nicht wie einen Akkordeoninhalt hinter `</summary>` setzen und die Karte nicht zusätzlich mit `fh-accordion` versehen.
- In den Seiten normalen Text oder Inline-HTML wie `<strong>`, `<em>` und `<br>` verwenden. Keine Markdown-Absätze, Überschriften, Listen, Links oder weiteren Bedienelemente in die Klickfläche einfügen.
- Für eine Bildseite immer `fh-flipcard-front` beziehungsweise `fh-flipcard-back` **und** `fh-flipcard-image` verwenden. Das Bild als `<img>` mit gültigem `src` und aussagekräftigem `alt` schreiben.
- Bilder werden mit `object-fit: cover` zugeschnitten. Wichtige Inhalte nicht am Bildrand platzieren. Falls die gesamte Abbildung sichtbar sein muss, ist `style="object-fit: contain"` am `<img>` möglich; dabei können freie Flächen entstehen.
- Für weitere Karten den vollständigen `<details>`-Block kopieren. Keine eigenen IDs, Checkboxen, Skripte oder Klick-Handler ergänzen.
- Einen kurzen Bedienhinweis vor die Karten setzen, etwa: „Klicke auf eine Karte, um die Rückseite zu sehen. Mit der Tastatur: Tab, dann Enter oder Leertaste.“

`preview.md` enthält im Abschnitt **Flipcards** drei funktionsfähige Beispiele mit Text–Text, Bild–Text und Text–Bild. Diese verwenden das mitgelieferte Bild `preview-assets/module.svg`. Die erste Karte hat eine lange Rückseite und die dritte eine lange Vorderseite, um Scrollen und gleiche Kartenhöhen zu prüfen.

## 6. Vollständiger Katalog der eigenen CSS-Klassen

| Klasse | Typ | Verwendung |
| --- | --- | --- |
| `fh-accordion` | Eigenständiger Baustein | Am `<details>` |
| `fh-accordion-content` | Unterelement | Inhaltscontainer innerhalb des Akkordeons |
| `fh-flipcard-grid` | Layoutcontainer | Optionales Raster um mehrere Flipcards |
| `fh-flipcard` | Eigenständiger Baustein | Am `<details>` der umdrehbaren Karte |
| `fh-flipcard-inner` | Unterelement | Umschließt beide Seiten innerhalb von `<summary>` |
| `fh-flipcard-front` | Unterelement | Vorderseite der Karte |
| `fh-flipcard-back` | Unterelement | Rückseite der Karte |
| `fh-flipcard-image` | Zusatzklasse | Zusammen mit der Vorder- oder Rückseitenklasse für ein flächiges Bild |
| `fh-flipcard-icon` | Unterelement | Umschalt-Symbol innerhalb von `<summary>` |
| `fh-card-grid` | Layoutcontainer | Umschließt die Kacheln |
| `fh-tile` | Eigenständiger Baustein | Am anklickbaren `<a>` |
| `fh-tile-content` | Unterelement | Inhaltscontainer innerhalb der Kachel |
| `fh-tile-label` | Unterelement | Kurzlabel innerhalb der Kachel |
| `fh-tile-text` | Unterelement | Beschreibung innerhalb der Kachel |
| `fh-tile-no-image` | Zusatzklasse | Zusammen mit `fh-tile`, wenn kein Bild vorhanden ist |
| `fh-box` | Eigenständiger Baustein | Weiße Infobox mit grünem Rand |
| `fh-box-soft` | Eigenständige Variante | Sanfte grüne Infobox |
| `fh-note` | Eigenständiger Baustein | Neutraler Hinweisrahmen |
| `fh-button` | Gestaltungsklasse | Vorzugsweise an Links |
| `fh-hero` | Layoutcontainer | Einleitung mit H1, H2 oder H3 und Strich darunter |
| `fh-card` | Eigenständiger Baustein | Nicht klickbare Inhaltskarte |
| `fh-question` | Gestaltungsklasse | Klassenkommentar vor einem Quiz-Frageabsatz; gestaltet Abstand und Fettschrift |

Die CSS-Variablen `--fh-*` sind Designwerte und keine Autorenklassen. Auch `:hover`, `[open]`, `::before` und `::after` sind Zustände beziehungsweise CSS-Pseudoelemente; sie werden nicht als Klassen eingetragen.

## 7. Auswahlhilfe und Prüfung vor Ausgabe

| Inhaltliche Absicht | Passender Baustein |
| --- | --- |
| Normal erklären oder aufzählen | Markdown-Absatz oder Liste |
| Ein echtes Zitat wiedergeben | Markdown-Blockquote |
| Lernziel oder Kernaussage hervorheben | `fh-box` |
| Einen Tipp ergänzen | `fh-box-soft` |
| Voraussetzungen oder Organisation nennen | `fh-note` |
| Zusatzwissen aufklappbar anbieten | `fh-accordion` |
| Frage oder Bild durch eine Antwort auf der Rückseite ergänzen | `fh-flipcard`, optional in `fh-flipcard-grid` |
| Mehrere Module verlinken | `fh-card-grid` mit `fh-tile` |
| Eine einzelne Aktion verlinken | `fh-button` |
| Einen Arbeitsauftrag gruppieren | `fh-card` |
| Einen Einstieg groß inszenieren | `fh-hero` |

Vor der Ausgabe prüfen:

- Sind nur vorhandene Klassen aus diesem Katalog verwendet?
- Sind alle Container geschlossen und alle Linkziele und Bildpfade gültig?
- Enthält jede Kachel `fh-tile-content` und einen aussagekräftigen Titel?
- Enthält jedes Akkordeon `<summary>` und `fh-accordion-content`?
- Enthält jede Flipcard beide Seiten in `fh-flipcard-inner` innerhalb von `<summary>` und das Umschalt-Symbol als separates Geschwisterelement?
- Haben Flipcard-Bildseiten die Zusatzklasse `fh-flipcard-image`, einen gültigen Bildpfad und einen passenden Alternativtext?
- Sind die Flipcards per Klick und Tastatur umdrehbar, und lassen sich längere Texte auf beiden Seiten vollständig scrollen?
- Bleiben alle Karten im Raster gleich hoch, auch wenn sie in einer schmalen Ansicht auf mehrere Zeilen umbrechen?
- Werden automatisch erzeugte Pfeile und „Mehr erfahren →“ nicht verdoppelt?
- Ist gewöhnlicher Inhalt weiterhin als Markdown geschrieben?

Die Klassennamen und Gestaltungsbeschreibungen wurden am CSS abgeglichen. Die `.lia-*`-Selektoren sind nicht einzeln gegen den aktuellen Interpreter-DOM verifiziert. Beispiele und Linkziele im Zielkurs in LiaScript prüfen; dieser Leitfaden ist keine Renderprüfung.
