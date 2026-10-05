Die Klasse ImporterResult dient der statistischen Auswertung eines Importvorgangs. Sie wird durch den Importer gefüllt. Bei Importern, welche einen Parser verwenden, wird das ParserResult in das ImporterResult eingefügt.

|Eigenschaft       |Bedeutung                                                                |
|------------------|-------------------------------------------------------------------------|
|datasetFromDate   |Datum des ältesten Datensatzes, der eingelesen wurde                     |
|datasetUntilDate  |Datum des jüngsten Datensatzes, der eingelesen wurde                     |
|filesAvailable    |Anzahl der insgesamt verfügbaren Dateien in diesem Importvorgang         |
|filesImported     |Anzahl der tatsächlich importierten Dateien                              |
|datasetsAvailable |Anzahl der insgesamt verfügbaren Datensätze                              |
|datasetsParsed    |Anzahl der erfolgreich gelesenen Datensätze                              |
|datasetsImported  |Anzahl der erfolgreich gespeicherten Datensätze                          |
|datasetsUpdated   |Anzahl der erfolgreich aktualisierten Datensätze                         |
|datasetsIgnored   |Anzahl der ignorierten Datensätze                                        |
|smartDataErrors   |Anzahl der aufgetretenen Fehler beim Senden der Daten an SmartData       |
|timeUsed          |Zeit die der Import benötigt hat                                         |

Das Ergebnis wird für das Logging und ggf. die Generierung von Fehlermeldungen verwendet.