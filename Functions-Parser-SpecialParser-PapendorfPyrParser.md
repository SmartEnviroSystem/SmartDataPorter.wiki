Dieser Parser kann Pyranometer-Daten aus xml basierten Dateien der Papendorf-Anlage extrahieren.

Die Dateien enthalten:
* Einstrahlungsdaten einer kompletten Stunde im Takt von 10 Sekunden.

Hinweise:
* Die Dateien werden mit gzip gepackt zur Verfügung gestellt. Sie werden durch entpackt, bevor sie an den Parser gestreamt werden.

Entwickler:

* Florian Fehring

## Ausgelesene Daten

Es werden folgende Daten ausgelesen:

|Name               | Beschreibung                               |Messwerttyp     |Messwerteinheit|
|-------------------|--------------------------------------------|----------------|---------------|
|ts                 | Zeitpunkt der Messung                      | ts             | ts            |
|irradiance         | Einstrahlungsstärke                        | irradiance8)   | W/m²          |

## Dateierkennung

Der Parser erkennt seine Zuständigkeit an folgenden Eigenschaften:

* Die Datei hat den Mime-Type application/xml
* Die Datei enthält in den ersten 1100 Bytes die Informationen `<item key="softwaretype" value="psescc_wxt520"/>` und `<item key="serial" value="CB6279P0412"/>`

## Import-Konfiguration

|Parameter|Bedeutung|Standard|Optional|
|---|---|---|---|
|mesurementsperminute|Anzahl der erwarteten Messwerte pro Minute| 6 | nein |

## Beispiel-Datei

Typische Beispieldatei: [PapendorfPyrParser.xml.gz](uploads/010a7e2e771c69e5363e306312497826/PapendorfPyrParser.xml.gz)

Hinweise:
- Die Dateien sind mit gz gepackt und werden durch den Importer entpackt.