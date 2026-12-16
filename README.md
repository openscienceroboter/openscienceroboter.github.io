# ROSA: Offenes Logbuch

ROSA ist der Open-Science-Roboter der Universität Luzern. Dieses Repository ist ihre kleine Webseite: Warum es sie gibt, wie sie sicher unterwegs ist und ein Logbuch aller Einsätze.

## Einsatz eintragen

1. [logbuch.md](logbuch.md) öffnen und auf das Stift-Symbol klicken.
2. Eine neue Zeile in die Tabelle schreiben: Datum (JJJJ-MM-TT), Ort, Pilotin/Pilot, Anlass, Gelernt.
3. Unten auf «Commit changes» klicken. Nach etwa einer Minute steht der Einsatz auf der Webseite.

Jede Änderung bleibt im Versionsverlauf von GitHub sichtbar. Das ist unser Änderungsjournal.

## Webseite einschalten

Für die Adresse `https://openscienceroboter.github.io`: auf GitHub ein Konto oder eine Organisation «openscienceroboter» anlegen und darin ein öffentliches Repository mit genau dem Namen `openscienceroboter.github.io`. Dann Settings → Pages → Source: «Deploy from a branch», Branch: `main`, Ordner: `/ (root)` → Save.

## Logos der Universität Luzern und der ZHB

Unten in der Fusszeile stehen die Logos der Universität Luzern und der ZHB Luzern in Weiss (`assets/unilu-logo.png`, `assets/zhb-logo.png`), weil die Fusszeile dunkelgrau ist.

## Logos

In `assets/` liegen das Logo von Open Science Zentralschweiz (oben links und auf ROSAs Weste) und #weareopenscience. Alle sind gelb und brauchen einen dunklen Hintergrund, auf der Webseite Dunkelgrau (#3F4247).

## Besucherzähler

Die Seite kann Besuche mit GoatCounter zählen, ohne Cookies und ohne persönliche Profile.

1. Auf goatcounter.com ein kostenloses Konto anlegen, zum Beispiel mit dem Code `rosa-unilu`.
2. In den Einstellungen dort «Allow adding visitor counts on your website» einschalten.
3. In `index.html` oben die Zeile `<meta name="goatcounter" content="">` ergänzen: `content="rosa-unilu"`.

Solange der Code leer ist, nimmt die Seite keine Verbindung zu GoatCounter auf.

## Feedback

Unter «Wie war's mit mir?» gibt es bis zu drei Wege:

- **E-Mail** an die Projektleitung, mit vorbereiteten Fragen. Selfies und Fotos können angehängt werden; veröffentlicht wird nur mit ausdrücklicher Erlaubnis. Ist immer da.
- **Öffentlich auf GitHub** als Issue. Erscheint automatisch, sobald die Seite auf github.io läuft. In den Repository-Einstellungen müssen «Issues» eingeschaltet sein.
- **Anonym** über ein Formular, zum Beispiel ein Umfrage-Tool der Universität. Dazu in `index.html` oben den Link eintragen: `<meta name="feedback-form" content="https://…">`. Ohne Link gibt es diesen Knopf nicht.

## Beratung per E-Mail

Die Knöpfe öffnen eine E-Mail mit dem Betreff «Anfrage über ROSA: …». So lässt sich zählen, wie viele Anfragen über ROSA kommen.

## Schrift

Die Webseite nutzt Hanken Grotesk, die freie Schrift, die den Logos am nächsten kommt. Sie liegt in `assets/fonts/` und wird nicht von Google geladen. Ausser dem Besucherzähler (falls eingeschaltet) lädt die Seite nichts von fremden Servern.

## Bild von ROSA

`assets/rosa.svg` und `assets/rosa.png` dürfen unter CC BY 4.0 frei verwendet werden. Das Logo auf der Weste ist davon ausgenommen.

## Zenodo und LORY

Jeder Release auf GitHub wird auf Zenodo archiviert, erhält eine DOI und wird der LORY-Community vorgeschlagen. Die Angaben dazu stehen in `.zenodo.json` und `CITATION.cff`.

Fachstelle Forschungsdatenmanagement und Open Science, Universität Luzern
