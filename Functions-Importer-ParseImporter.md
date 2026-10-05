ParseImporter is the top class for all Importers that support data parsing. It's task is to realise the connection between Importer and Parser.

# Configuration

ParseImporter has only one configuration option to name the Parser that should be used for import.

|Parameter |Description            |Default |Optional|
|----------|---------------------- |--------|--------|
|parser    |Parsers name           |-       |no      |

Every Importer extending the ParseImpoter inherits this configuration option.