Dieser API Endpunkt stellt Funktionen zur Abfrage der [Transportmedien](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) zur Verfügung.
Für nähere Informationen zum Objekt `TransportMedium` siehe [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium)

> 🌐 http://217.160.66.229:8080/api/transport

> ⚠️ Dieser Endpunkt ist zum aktuellen Zeitpunkt unvollständig und unterliegt Änderungen.

## Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | /api/transport        | Gibt Liste aller verfügbaren [Transportmedien](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) zurück | - | [JSON](#response-body)
| GET    | /api/transport/size        | Gibt Liste aller verfügbaren [Größen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe) zurück | - | [JSON](#response-body)
| GET    | /api/transport/size/{id}   | Gibt Liste aller verfügbaren [Größen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe)-Varianten für ein spezifisches [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) mit `transportMediumName=id`  zurück | - | [JSON](#response-body)
| GET    | /api/transport/fuel        | Gibt Liste aller verfügbaren [Treibstoff](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff) zurück | - | [JSON](#response-body)
| GET    | /api/transport/fuel/{id}   | Gibt Liste aller verfügbaren [Treibstoff](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff)-Varianten für ein spezifisches [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) mit `transportMediumName=id`  zurück | - | [JSON](#response-body)

## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
> ⚠️ In späteren Versionen, wird hier ein Autorisierungsnachweis nötig sein.

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** ein Array mit allen verfügbaren Transportmedien zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON Array  | Liste aller verfügbarer Transportmedien    | JSON  |

#### Beispiel Response Body
```json
[
    {
        "transportMediumConsumption":0.069517,
        "transportMediumFileName":"Pkw_PHEV_Otto_gross_DE_2020_50.htm.htm",
        "transportMediumName":"Pkw",
        "transportMediumFuel":"PHEV_OTTO",
        "transportMediumSize":"LARGE",
        "transportMediumId":152
    },
    {
        "transportMediumConsumption":0.13505,
        "transportMediumFileName":"Pkw_Diesel_mittel_DE_2020_Basis.htm.htm",
        "transportMediumName":"Pkw",
        "transportMediumFuel":"DIESEL",
        "transportMediumSize":"MEDIUM",
        "transportMediumId":153
    }
]
```