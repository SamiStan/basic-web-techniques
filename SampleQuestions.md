# Beispielfragen – Kurze Antworten

## World Wide Web Allgemein

1. **Wichtigste Technologien:** URL (Adressierung), HTTP (Übertragungsprotokoll) und HTML (Struktur/Auszeichnung von Dokumenten).
2. **Adressierung von Ressourcen:** Über URIs/URLs, die Protokoll, Host und Pfad zur Ressource festlegen.
3. **Allgemeine URL-Bestandteile:** Schema/Protokoll, Host/Domain (optionaler Port), Pfad sowie optionale Query-Parameter und Fragmente.

## Webserver

1. **Was ist ein Webserver?** Ein Computer/System oder eine Server-Software (z. B. Apache, Nginx, IIS), die Websites hostet und Ressourcen ausliefert.
2. **Was macht ein Webserver?** Nimmt HTTP/HTTPS-Anfragen entgegen, verarbeitet sie (optional mit Backend-/Datenbanklogik) und liefert Antworten zurück.
3. **Wie kann Inhalt gespeichert werden?** Als statische Dateien auf der Festplatte oder dynamisch generiert über Anwendungscode und Datenbanken.
4. **Wie wird Inhalt beschrieben?** Primär mit HTML (Struktur/Semantik), gestaltet mit CSS und interaktiv gemacht mit JavaScript.

## Webclient

1. **Was ist ein Webclient?** Software, die Ressourcen von einem Webserver anfordert, empfängt und darstellt.
2. **Was macht ein Webclient?** Baut Verbindungen auf, sendet HTTP-Requests, parst HTML/CSS/JS und zeigt die Seite an.
3. **Sind Webclient und Webbrowser dasselbe?** Im Alltag oft ja, technisch ist ein Browser aber nur eine Art von Webclient (neben CLI-Tools, API-Clients usw.).

## Hello World

1. **HTML `<head>`-Element:** Enthält Metadaten (Zeichensatz, Titel, Links zu Stylesheets/Skripten), die nicht als Hauptinhalt der Seite angezeigt werden.
2. **Bedeutung von `<!DOCTYPE html>`:** Dokumenttyp-Deklaration, die dem Browser vorgibt, im HTML5-Standards-Modus zu rendern.
3. **Die zwei obersten Elemente in `<html>`:** `<head>` und `<body>`.
4. **Text hervorheben:** Mit `<em>...</em>` (semantische Betonung), im Browser standardmäßig kursiv dargestellt.
5. **Wichtigen Text auszeichnen:** Mit `<strong>...</strong>` (starke Wichtigkeit), im Browser standardmäßig fett dargestellt.

# Reading Assignment 2: WWW and HTML – Antworten

## HTML

1. **Komponenten eines HTML-Elements:** Start-Tag (optional mit Attributen), Inhalt (Text oder verschachtelte Elemente) und End-Tag (außer bei Void-Elementen).
2. **Void Elements & Schreibweise:** Elemente ohne End-Tag und ohne Inhalt (z. B. `<meta>`, `<link>`, `<img>`, `<br>`), im HTML5-Stil als `<br>` / `<img src="Team.jpg" alt="Team">` (oder `<br />` im XHTML-/Handout-Stil).
3. **Attribute:** Name-Wert-Paare im Start-Tag (z. B. `lang="en"`, `href="..."`, `src="..."`, `alt="..."`), die Zusatzinfos liefern.
4. **HTML5-DOCTYPE:** `<!DOCTYPE html>`
5. **Syntaktisch korrekte Beispiele:**
   - **Article:** `<article>...</article>`
   - **Body:** `<body>...</body>`
   - **Line break:** `<br>` (bzw. `<br />`)
   - **Headings:** `<h1>...</h1>` bis `<h6>...</h6>`
   - **Head (Meta-Bereich):** `<head>...</head>`
   - **Top-Level-Element:** `<html lang="en">...</html>`
   - **Bild `Team.jpg`:** `<img src="Team.jpg" alt="Team">`
   - **Paragraph:** `<p>...</p>`
   - **Section:** `<section>...</section>`
   - **Titelzeile:** `<title>Seitentitel</title>`
   - **Link:** `<a href="seite.html">Linktext</a>`
   - **Kommentar:** `<!-- Kommentar -->`
   - **Head mit Title & Meta:**

     ```html
     <head>
       <meta charset="utf-8">
       <title>Titel</title>
     </head>
     ```

## CSS

1. **Komponenten einer CSS-Regel:** Selector (z. B. `h1`), geschweifte Klammern `{ ... }` und Declaration Block mit einer oder mehreren Declarations (`property: value;` – Eigenschaft und Wert, getrennt durch `:`, beendet mit `;`).
2. **Kombinatoren:**
   - Direct child: `div > p`
   - Descendant: `div p`
   - Adjacent sibling: `h1 + p`
   - General sibling: `h1 ~ p`
3. **Farben:** Farbname (`red`, `navy`) oder Hex-Notation (`#ff0000`, `#1e40af`).
4. **Color & Background Color:** `color: #111827;` und `background-color: #f8fafc;`
5. **Pseudo-Klassen für `<a>`:** `:link`, `:visited`, `:hover`, `:active` (Merkhilfe: LVHA).
6. **Background Image:** `background-image: url("bg.png");`
7. **Text Alignment:** `text-align: left;` / `right;` / `center;` / `justify;`
8. **Text Decoration:** `text-decoration: overline;` / `underline;` / `line-through;`
9. **Text Transformation:** `text-transform: uppercase;` / `lowercase;` / `capitalize;`
10. **Serif vs. Sans-serif:** Serifenschriften haben kleine Abschlussstriche („Füße“, z. B. Times New Roman), Sans-Serif-Schriften haben glatte Enden ohne Serifen (z. B. Arial, Helvetica).
11. **Font Families:** `font-family: Arial, Helvetica, sans-serif;`
12. **Font Style:** `font-style: normal;` und `font-style: italic;`
13. **Font Sizes:** `font-size: 16px;` (auch `rem`, `em`, `%`)
14. **Font Weights:** `font-weight: normal;` / `bold;` (oder numerisch wie `400`, `700`)

# Listen und Tabellen (Antworten)

## HTML für Listen

1. Start-Tags:
   - Geordnete Liste: `<ol>`
   - Ungeordnete Liste: `<ul>`
   - Beschreibungsliste: `<dl>`
   - Listeneintrag: `<li>`
   - Beschreibungsbegriff: `<dt>`
   - Beschreibungswert: `<dd>`

## CSS für Listen

1. `list-style-type: square;`
2. `list-style-image: url("my-bullet.png");`
3. `list-style-type: upper-roman;`
4. `list-style-position: inside;`
5. `list-style-position: outside;`

## HTML für Tabellen

1. Start-Tags:
   - Tabelle: `<table>`
   - Tabellenzeile: `<tr>`
   - Tabellenkopf: `<thead>`
   - Kopfzelle: `<th>`
   - Tabellenkörper: `<tbody>`
   - Datenzelle: `<td>`
   - Tabellenfuß: `<tfoot>`
   - Fußzelle: `<td>` (bzw. `<th>`, kein eigenes Tag für Fußzellen)

## CSS für Tabellen

1. `border: 1px dotted #000000;`
2. `border: 1px solid #ff0000; border-radius: 8px;`
3. `border-collapse: collapse;`

## Advanced CSS (Antworten)

### Box Model

1. **Eigenschaften von Block-Elementen:** Beginnen immer in einer neuen Zeile, nehmen die gesamte verfügbare Breite ein und akzeptieren Breite, Höhe sowie Abstände (`margin`, `padding`).
2. **Eigenschaften von Inline-Elementen:** Beginnen nicht in einer neuen Zeile, nehmen nur so viel Breite wie nötig ein und akzeptieren in der Regel keine explizite Breite/Höhe (sowie keine vertikalen `margin`-Abstände).
3. **Was ist `margin` und wo liegt es?** Der Außenabstand eines Elements. Er liegt ganz außen, außerhalb der `border` (Rahmen), und schafft Abstand zu benachbarten Elementen.
4. **Was ist `padding` und wie unterscheidet es sich von `margin`?** Der Innenabstand zwischen dem Inhalt (`content`) und dem Rahmen (`border`). Im Gegensatz zu `margin` liegt `padding` innerhalb der Box und übernimmt die Hintergrundfarbe des Elements.

### Classes and IDs

1. **Selektor für eine Klasse:** `.klassenname`
2. **Selektor für ein bestimmtes HTML-Element mit einer Klasse:** `p.klassenname`
3. **Selektor für eine ID:** `#idname`
4. **Selektor für ein bestimmtes HTML-Element mit einer ID:** `div#idname`
5. **Start-Tag mit Klasse:** `<p class="klassenname">`
6. **Start-Tag mit ID:** `<div id="idname">`
7. **Klassen – ein oder mehrere Elemente?** Eines oder **mehrere** Elemente.
8. **IDs – ein oder mehrere Elemente?** Genau **ein** eindeutiges Element.
9. **Wie oft dürfen Klassen / IDs pro Seite vorkommen?** Klassen dürfen **beliebig oft** vorkommen, eine ID sollte pro Seite **nur einmal** vergeben werden.

### Floating

1. **Nach links floaten:** `float: left;`
2. **Floating beenden:** Für eine bestimmte Richtung `clear: left;` oder `clear: right;`, für alle Richtungen `clear: both;`.


## GitHub

<https://github.com/SamiStan/basic-web-techniques>
