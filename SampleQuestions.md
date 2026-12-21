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

## GitHub

<https://github.com/SamiStan/basic-web-techniques>
