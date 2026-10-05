# SmartDataPorter

Dieses Projekt soll den Import von Daten für beliebige Sensor-Module vereinheitlichen und für das dynamische Datenbankschema nutzbar machen.


* Status: Im Einsatz
* Version: 1.0
* Vorgänger: 
  * 2015_04_SCL_Importer
  * SmartMonitoring

## Administration

* [Installation](Administration/Installation)
* [Dependencies](Administration/Dependencies)

## Functions

  * [Functions overiew](Functions)
  * [Importer](Importer)
    * [Starting Imports](Importer/Starting Imports)
    * [Automate Imports](Importer/Automate Imports)
    * [Logging Results](Importer/Logging Results)
    * Importer types
      * [SmartData Import](Importer/Importer Types/SmartData Import)
      * [Bulk Import](Importer/Importer Types/Bulk Import)
      * [Value Import](Importer/Importer Types/Value Import)
    * [Importer](Importer)
      * [ParseImporter](Importer/Importer Sources/ParseImporter)
         * [StreamImporter](Importer/Importer Sources/ParseImporter/StreamImporter) 
            * [FilesImporter](Importer/Importer Sources/ParseImporter/StreamImporter/FilesImporter)
               * [FTPImporter](Importer/Importer Sources/ParseImporter/StreamImporter/FilesImporter/FTPImporter)
               * [HTTPImporter](Importer/Importer Sources/ParseImporter/StreamImporter/FilesImporter/HTTPImporter)
               * [WebCrawlerImporter](Importer/Importer Sources/WebCrawlerImporter)
            * [RequestImporter](Importer/Importer Sources/ParseImporter/StreamImporter/RequestImporter)
            * [RESTImporter](Importer/Importer Sources/RESTImporter)
      * [DatabaseImporter](Importer/Importer Sources/DatabaseImporter) 
    * Parser
      * Generic Parser
        * [CSVParser](Parser/Generic Parser/CSVParser)
        * [JSONParser](Parser/Generic Parser/JSONParser)
        * [NetCDFParser](Parser/Generic Parser/NetCDFParser)
        * [XLSXParser](Parser/Generic Parser/XLSXParser)
        * [FileAnalyserParser](Parser/Generic Parser/FileAnalyserParser)
      * Special Parser
        * [OpenWeatherMapParser](Parser/Special Paser/OpenWeatherMapParser)
        * [PapendorfPvParser](Parser/Special Paser/PapendorfPvParser) PV-Modul-Daten aus einer Papendorf-Anlage
        * [PapendorfWXTParser](Parser/Special Paser/PapendorfWXTParser) Wetter-Daten aus einer Papendorf-Anlage
        * [PapendorfPyrParser](Parser/Special Paser/PapendorfPyrParser) Pyranometer-Daten aus einer Papendorf-Anlage
        * [CSIParser](Parser/Special Paser/CSIParser) Dateien im CSI-XML Format (z.B. von der CR1000 Wetterstation)
        * [PVServeKennlinienParser](Parser/Special Paser/PVServeKennlinienParser)
        * [GebaeudeDPVParser](Parser/Special Paser/GebaeudeDPVParser)

## Anwendung-Szenarien

Hier finden Sie Beispiele und Anleitungen zur Umsetzung konkreter Anwendungsfälle.

* [Datenimport von openmeteo](Anwendungen/openmeteo) (JSON Parser)
* [Datenimport von pegelonline.wsv.de](Anwendungen/pegelonline) (JSON Parser)

## Entwicklerhandbuch

  * Diagramme
    * [Klassendiagramm Importer und Parser](entwicklung/ImportParserClassdiagram)
  * [Importablauf](entwicklung/Importablauf)
  * [Fehlerbehandlung](entwicklung/Fehlerbehandlung)
  * Importer
    * [Neuen Importer schreiben](entwicklung/NeuerImporter)
    * [ImporterResult](entwicklung/ImporterResult)
  * Parser
    * [Neuen Parser schreiben](entwicklung/NeuerParser)
    * [ParserResult](entwicklung/ParserResult)
  * REST-Schnittstelle
    * [ImporterResource](entwicklung/API/ImporterResource)

## Tests

Die Testfälle sind im Projekt "smartdataportertestclient" implementiert.

* Testfälle
   * [CSIImport](tests/csiimport)
   * [CSVImport](tests/csvimport)
   * [Laborhellkennlinienimport](tests/laborhellkennlinienimport)
   * [OpenWeatherMapImport](tests/openweathermapimport)
   * [PapendorfPyranometerImport](tests/papendorfpyranometerimport)
   * [PapendorfPVImport](tests/papendorfpvimport)
   * [PapendorfWXTImport](tests/papendorfwxtimport)
   * [PVPMHellkennlinienImport](tests/pvpmhellkennlinienimport)
   * [PVServeDunkelkennlinienImport](tests/pvservedunkelkennlinienimport)
   * [StammdatenImport](tests/stammdatenimport)
   * [XLSXImport](tests/xlsximport)
* [Testlog](tests/testlog)