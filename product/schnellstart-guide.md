# RechnungLokal 2027 – Schnellstart-Guide

Vielen Dank, dass du dich für **RechnungLokal 2027** entschieden hast!
Dieses Paket enthält alles, was du als Kleinunternehmer, Freiberufler oder Nebengewerbler brauchst, um 2027 ohne monatliches Buchhaltungs-Abo und ohne Cloud-Zwang sauber zu arbeiten.

## Inhalt deines Pakets
1. `rechnunglokal-2027.html` – Die komplette Offline-Web-App (läuft direkt per Doppelklick in jedem modernen Browser: Chrome, Edge, Firefox, Safari).
2. `beispiel-xrechnung.xml` – Eine echte EN-16931-/UBL-2.1-XRechnung zum sofortigen Testen im Viewer.
3. `templates/euer-2027-vorlage.csv` – Excel- & LibreOffice-Vorlage für deine Einnahmenüberschussrechnung 2027 (UTF-8, direkt mit Doppelklick in Excel lesbar).
4. `templates/rechnungsbuch-2027.csv` – Vorlage für dein fortlaufendes Rechnungsausgangsbuch.

---

## Start in 3 Minuten

### Schritt 1: Eigene Absenderdaten hinterlegen
1. Öffne `rechnunglokal-2027.html` per Doppelklick im Browser.
2. Klicke oben auf **„4. Einstellungen & Backup“**.
3. Trage deinen Namen/Firmennamen, Anschrift, Steuernummer (oder USt-IdNr.) und IBAN ein und klicke auf **„Absenderdaten speichern“**.
   - Alle Angaben bleiben **ausschließlich lokal** in deinem Browser gespeichert.

### Schritt 2: Eingehende E-Rechnungen (XRechnung / ZUGFeRD) lesen & prüfen
- Seit dem **01.01.2025** müssen alle Unternehmen in Deutschland – auch Kleinunternehmer – E-Rechnungen empfangen können. Ab dem **01.01.2027** senden alle B2B-Unternehmen mit über 800.000 € Vorjahresumsatz verpflichtend E-Rechnungen.
- Ziehe eine erhaltene `.xml`-Datei einfach in den Tab **„1. E-Rechnung Viewer & Prüfer“** (oder teste direkt mit `beispiel-xrechnung.xml` bzw. dem Button **„Demo-XRechnung laden“**).
- Du siehst sofort:
  - Alle Pflichtfelder nach § 14 UStG / EN 16931 im Ampel-Check
  - Eine sauber formatierte Rechnungsansicht zum Drucken/PDF-Speichern
  - Den 1-Klick-Button **„In EÜR 2027 als Ausgabe buchen“**

### Schritt 3: Eigene Rechnungen & XRechnungen erstellen
- Öffne Tab **„2. Rechnungs- & XRechnung-Generator“**.
- Wähle oben deinen Steuerstatus:
  - **Kleinunternehmer (§ 19 UStG)**: setzt automatisch 0 % USt und den gesetzlichen Pflichthinweis.
  - **Regelbesteuerung**: erlaubt 19 %, 7 % oder 0 % USt je Position.
- Füge beliebig viele Positionen hinzu und lade die Rechnung als **XRechnung (.xml)** herunter oder drucke sie direkt als **PDF**.

### Schritt 4: EÜR 2027 & § 19 UStG Grenzen im Blick behalten
- Im Tab **„3. EÜR 2027 & § 19 UStG Tracker“** siehst du jederzeit:
  - Deine summierten Einnahmen, Ausgaben und deinen vorläufigen Gewinn
  - Deine aktuelle Auslastung der **Kleinunternehmer-Grenzen** (25.000 € Richtwert / Vorjahresgrenze, 100.000 € Sofortgrenze im laufenden Jahr)
  - Die Monatsgrafik und die Summen nach EÜR-Kategorien
- Mit **„Excel-Export (.csv)“** exportierst du alle Buchungen jederzeit für Excel, LibreOffice, ELSTER oder deinen Steuerberater.

---

## Datenschutz & Sicherung
- **100 % lokal:** RechnungLokal 2027 sendet keinerlei Rechnungs- oder Finanzdaten an externe Server.
- **Backup-Tipp:** Klicke einmal im Monat unter **„4. Einstellungen & Backup“** auf **„Vollständiges Backup (.json) laden“** und lege die Datei z. B. auf einem USB-Stick oder in deinem eigenen verschlüsselten Backup-Ordner ab.
- **Aufbewahrungspflicht:** Bewahre empfangene E-Rechnungen im ursprünglichen XML-Format unveränderbar auf (GoBD-Grundsätze).

> *Rechtlicher Hinweis: RechnungLokal 2027 ist ein technisches Werkzeug zur eigenen Rechnungs- und Belegorganisation. Es ersetzt keine individuelle Steuer- oder Rechtsberatung.*
