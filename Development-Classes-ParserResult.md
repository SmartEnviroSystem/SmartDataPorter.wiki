Das ParserResult ist von den implementierten Parsern zu füllen. Es dient der statistischen Auswertung eines Parsevorgangs. Es wird an den Importer zurückgegeben und von diesem in das ImporterResult eingefügt. Dadurch wird es an den Aufrufer zurückgegeben.

Eigenschaften des ParserResults und ihre Bedeutung:

|Eigenschaft       |Bedeutung                                                                |
|------------------|-------------------------------------------------------------------------|
|datasetFromDate   |Datum des ältesten Datensatzes, der eingelesen wurde                     |
|datasetUntilDate  |Datum des jüngsten Datensatzes, der eingelesen wurde                     |
|datasetsAvailable |Anzahl der insgesamt verfügbaren Datensätze                              |
|datasetsParsed    |Anzahl der erfolgreich gelesenen Datensätze                              |
|datasetsNotParsed |Anzahl der Datensätze, die nicht geparst werden konnten                  |

Das Ergebnis wird für das Logging und ggf. die Generierung von Fehlermeldungen verwendet.