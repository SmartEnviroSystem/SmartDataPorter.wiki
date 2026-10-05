# Installation

## Voraussetzungen

- Java Application Server (z.B. Payara)
- Installierte SmartData Instanz

## Installation SmartDataPorter

1. Die SmartDataPorter.war auf dem Server deployen

Hinweis: SmartDataPorter benötigt keine eigene Datenbank

## Konfiguration

Die Konfiguration der Anwendung erfolgt in der SmartDataPorter_config.properties. Diese muss im config-Verzeichnis der Domain angelegt werden. (z.B. /opt/payara5/domains/domain1/config)

### Konfigurationseinträge

SmartDataPorter selbst benötigt keine Konfiguration. Die Konfiguration für den Import muss der Schnittstelle in Form von JSON mitgeliefert werden. Welche Konfiguration notwendig ist, hängt vom Importer und Parser ab. Beispiele dazu befinden sich auf den Dokumentationsseiten der Importer und Parser.

Zum Aktivieren des Debug-Modus mit erweiterten Logging kann die Datei SmartDataPorter_config.properties im Konfigurationsverzeichnis des Servers angelegt werden und mit dem Eintrag debug = true versehen werden.

### Absicherung

Die Absicherung der REST-Schnittstelle erfolgt mit SmartUserAuth. Die notwendigen und möglichen Konfigurationseinträge hierfür entnehmen Sie bitte der SmartUser Dokumentation.
Ist keine Konfiguration vorhanden können alle Schnittstellen frei genutzt werden.