# Änderungen

Build: 1.9.5b5 (22)<br>
Commit: [51eb646e6530b79d4d8bea0bcac17c9368ef6833](https://github.com/harzmann/fleet_mde/commit/51eb646e6530b79d4d8bea0bcac17c9368ef6833)<br>
Build-Zeitpunkt: 2026-11-30T20:06:30Z

# ChangeLog

## Unveröffentlicht

### Bereitstellung und Prüfung

- Signierte Kunden-APK `1.9.5b5` (VersionCode 22) am 30.11.2026 veröffentlicht; Download, SHA256 und APK-Signatur erfolgreich geprüft.
- Vollständiger Android-Build und SOAP-Regressionstests mit ksoap2 3.6.4 erfolgreich. Der zugehörige Webservice `1.3.12.0` ist produktiv verfügbar; nach Installation der APK die Auftragslisten neu laden.

## 2026-11-30 - 1.9.5b5

- Werkstattauftragslisten und -details lesen SOAP-nil ohne NullPointerException. Leere Termine bleiben leer; alte Ersatzdaten werden nicht als echte Termine angezeigt.
- Die Antwortfelder bleiben an ihren bisherigen Positionen; vorhandene Termine und AW-Bruchteile wie 0,01 werden beim Bearbeiten der Beschreibung weitergegeben.
- Kompatibel mit den nullable Terminen und Double-AW-Werten des Webservices 1.3.12.0. Nach einem Serverupdate die Auftragsliste neu laden.
- Regressionstests verwenden die echte ksoap2-3.6.4-Bibliothek und vom Webservicevertrag serialisierte Beispielantworten.


## 2026-11-02 - 1.9.5b4

### Werkstattauftraege
- Der Fahrzeugfilter fuer offene Werkstattauftraege fasst Auftraege derselben KFZ-Nr. nun zu einem Suchbegriff zusammen.
- Statusmeldungen in den Auftragslisten zeigen Umlaute korrekt an.
- Bei der Neuanlage eines Werkstattauftrags wird KundenNr im Webservice-Aufruf mit 0 uebergeben.
- Beim Bearbeiten eines Werkstattauftrags wird KundenNr im Webservice-Aufruf mit 0 uebergeben, sofern KFZNr groesser 0 ist.
- Beim Bearbeiten eines Werkstattauftrags wird KFZNr im Webservice-Aufruf mit 0 uebergeben, sofern KundenNr groesser 0 ist.
- Die App sendet fuer die ueberarbeiteten Webservice-Funktionen weiterhin 0 fuer ungenutzte Referenzen; der Webservice schreibt daraus Datenbank-NULL. Bei UpdateOrder gewinnt KFZNr, falls KFZNr und KundenNr beide groesser 0 sind.
- Beim Laden offener Werkstattauftraege werden KFZNr und KundenNr zusaetzlich ueber ihre Webservice-Property-Namen auf die erwarteten App-Indizes gelegt, damit Kundenauftraege beim Bearbeiten ihre KundenNr behalten.
- Beim Bearbeiten von Kundenauftraegen verwendet die App ausschliesslich WAKundenNr fuer den UpdateOrder-Kundenbezug.

### Pruefung
- Debug- und Release-Build mit `.\gradlew.bat :app:assembleDebug :app:assembleRelease` erfolgreich geprueft. Zehn gezielte Pruefungen der Fahrzeug-/Kundenreferenzen bestanden. Die signierte Kunden-APK wird ueber den bestehenden GitHub-Workflow veroeffentlicht.

## 2026-06-11 - 1.9.5b3

### Lagerbestand
- Der Menuepunkt `Lagerbestand` ist im Hauptmenue wieder aktiv und oeffnet eine eigene read-only Lagerbestandsuebersicht.
- Lagerbestaende werden ueber die vorhandenen Webservice-Daten geladen und nach Artikel ID, Artikel Matchcode/Bezeichnung sowie Lagerstelle gefiltert.
- Artikel ID und Artikel Matchcode verwenden die gleiche Anordnung mit Barcode-Schaltflaechen wie im Lagerzugang.
- Die Artikel-ID-Eingabe oeffnet eine numerische Tastatur.
- Die Artikel-Matchcode-Lupe oeffnet die Artikelauswahl analog zum Lagerzugang und uebernimmt den ausgewaehlten Artikel in die Filter.
- Die Ergebnisliste aktualisiert sich direkt waehrend der Eingabe; `Neu laden` setzt die Eingaben zurueck und laedt die Daten neu.

### Pruefung
- Der Debug-Build wurde mit `.\gradlew.bat :app:assembleDebug` erfolgreich geprueft.

## 2026-06-10 - 1.9.5b2

### Lagerzugang Einkauf
- Der Lagerzugang ist ueber das Hauptmenue wieder aktiv aufrufbar und verwendet den gleichen aktiven Button-Stil wie die uebrigen Hauptfunktionen.
- Die Lieferantenauswahl wurde auf ein kombiniertes Such- und Dropdown-Feld umgestellt.
- Lieferanten koennen nach Lieferanten-Nr., KreditorNr. und Lieferantenname gesucht und ueber eine Auswahlliste ausgewaehlt werden.
- Lieferanten-Barcodes werden gegen die geladene Lieferantenliste aufgeloest.
- Lagerzugaenge werden ueber `CreateReceiptPosition` gebucht; die zuletzt erfolgreich gebuchte Position kann ueber `DeleteReceiptPosition` geloescht werden.
- Der Statusbereich zeigt nach Buchung oder Loeschung den letzten Vorgang der aktuellen Sitzung an.

### Bedienung und Layout
- Die Lagerzugang-Maske wurde an die Artikelerfassung im Werkstattauftrag angeglichen.
- Artikel-ID, Artikel-Matchcode, Lieferant, Menge, E-Preis und die Aktionsbuttons wurden in Ausrichtung und Bedienlogik vereinheitlicht.
- Die separate Artikel-ID-Lupe wurde in Lagerzugang und Werkstattauftrag entfernt; Suche per Enter und Barcode bleibt erhalten.
- Fuer Lieferanten wurde eine eigene Lupen-Schaltflaeche mit gefilterter Auswahlliste ergaenzt.

### Webservice
- `DeleteReceiptPosition` wurde im Webservice-Wrapper ergaenzt.

### Pruefung
- Der Debug-Build wurde mit `.\gradlew.bat assembleDebug` erfolgreich geprueft.

## 2026-05-20

### Werkstattaufträge
- Der Bereich `Werkstattauftrag` wurde um einen neuen Zwischen-Screen erweitert. Anwender können dort zwischen `Auftrag anlegen`, `Auftrag bearbeiten` und `Artikel erfassen` wählen.
- Neue Werkstattaufträge können direkt in der App angelegt werden. Die Anlage nutzt die Fahrzeugliste aus dem Webservice, unterstützt die Suche nach KFZ-Nr. und Kennzeichen und übergibt die Daten an `CreateOrder`.
- Offene Werkstattaufträge können bearbeitet werden. Die App zeigt eine filterbare Liste offener Aufträge, öffnet den gewählten Auftrag in einem Bearbeiten-Screen und speichert Änderungen über `UpdateOrder`.
- Die bestehende Artikelerfassung für Werkstattaufträge bleibt erhalten und ist weiterhin über den neuen Zwischen-Screen erreichbar.

### Zeiterfassung
- Werkstattaufträge können in der Zeiterfassung nun zusätzlich über eine filterbare Auswahlliste ausgewählt werden.
- Die Auswahl nutzt die bereits geladenen offenen Werkstattaufträge und filtert per Teilsuchbegriff nach KFZ-Nr. oder Kennzeichen.
- Direkte WA-Nr.-Eingabe und Barcode-Scan bleiben unverändert nutzbar.

### Bedienung
- Fahrzeug- und Auftragsauswahl wurden vereinheitlicht: KFZ-Nr. und Kennzeichen können über kombinierte Suchfelder gefunden werden.
- Die Liste offener Werkstattaufträge wurde für mobile Geräte verbessert und scrollt im verfügbaren Bildschirmbereich.
- Anzeigen für Fahrzeug und Datum wurden vereinheitlicht: Fahrzeugdaten erscheinen als `KFZ-Nr. / Kennzeichen`, WA-Daten ohne Uhrzeit.

### Webservice
- Die Verarbeitung von Webservice-Antworten wurde robuster gemacht, insbesondere bei variabler Feldanzahl, SOAP-Fehlern, optionalen Feldern und Datumswerten.
- Datumswerte werden für Anlage und Bearbeitung so formatiert, dass ungültige XML-Zeiten wie `24:00:00` vermieden werden.
- Leere optionale Felder werden beim Senden geeignet behandelt, damit sie serverseitig als leer bzw. `null` verarbeitet werden können.

### Android
- Manifest-Hinweise zu SDK-Angaben, Kamera/NFC-Features und Barcode-Scanner-Orientation wurden bereinigt.

### Prüfung
- Der Debug-Build wurde mit `.\gradlew.bat assembleDebug` erfolgreich geprüft.

