Dieser Parser ist noch nicht getestet!

Dieser Parser kann Daten aus XLSX (Microsoft Excel) auslesen.

Die Dateien enthalten:
* Beliebige Messwerte
* In der ersten Zeile befinden sich die Namen der Messwerte
* In allen weiteren Zeilen befinden sich die Messwerte

Entwickler:

* Dennis Starke
* Cem Basoglu

## Ausgelesene Daten

Der Parser kann alle in einer Excel vorkommenden Daten auslesen.

## Import-Konfiguration

|Parameter                          |Bedeutung|Standard|Optional|
|-----------------------------------|---------|--------|--------|
|dataset_vertical_header   |Gibt die Koordinate der Zelle an, in der die Kopfzeile für vertikal angeordnete Daten beginnt                     |        |ja      |
|dataset_vertical_start    |Gibt die Koordinate der Zelle an, in der die Daten für vertikal angeordnete Daten beginnen                                |        |ja      |
|dataset_horizontal_header |Gitb die Koordinate der Zelle an, in der die Kopfzeile horizontal angeordneter Daten beginnt                                 |A1      |ja      |
|dataset_horizontal_start  |Gibt die Koordinate der Zelle an, in der die Daten für horizonal angeordnete Daten beginnen                                |A2      |ja      |
|dataset_flatten           |Gibt an, ob die Daten flachgedrückt werden sollen (d.h. die einzelnen Datensätze werden zu einem Datensatz vereint mit fortlaufender Numerierung der Messwerte z.B. u wird zu u_0, u_1 ..., u_n                                      |false   |ja      |
dataset_importdate         |Gibt die Koordinate an, in der ein Datum steht, das als Importdatum des Datensatzes verwendet werden soll             |now()   |ja      |

## Dateierkennung

Der Parser erkennt seine Zuständigkeit an folgenden Eigenschaften:

* Die Datei hat den Mime-Type application/vnd.openxmlformats-officedocument.spreadsheetml.sheet

## Beispiel-Datei

Typische Beispieldatei: [XLSXParser.xlsx](uploads/e39ad49a08c56fd66d9529a84e13df2b/XLSXParser.xlsx)