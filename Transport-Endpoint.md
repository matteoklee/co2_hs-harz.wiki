Dieser API Endpunkt stellt Funktionen zur Abfrage der Transportmedien zur Verfügung.

> 🌐 http://217.160.66.229:8080/api/transport

> ⚠️ Dieser Endpunkt ist zum aktuellen Zeitpunkt unvollständig und unterliegt Änderungen.

## Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | /api/transport        | Gibt ein Array aller verfügbaren Transportmedien zurück | - | [JSON](#response-body)                      |



## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
> ⚠️ In späteren Versionen, wird hier ein Autorisierungsnachweis benötigt sein.

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** ein Array mit allen verfügbaren Transportmedien zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| transportMedia   | JSON Array  | Liste aller verfügbarer Transportmedien    | JSON  |

#### Beispiel Response Body
```json
[
    {
        "transportMediumEntity":{
            "transportMediumId":152,
            "transportMediumFileName":"Pkw_PHEV_Otto_gross_DE_2020_50.htm.htm",
            "transportMediumName":"Pkw",
            "transportMediumSize":"LARGE",
            "transportMediumFuel":"PHEV_OTTO",
            "transportMediumConsumption":0.069517
        },
        "transportMediumConsumption":0.069517,
        "transportMediumFileName":"Pkw_PHEV_Otto_gross_DE_2020_50.htm.htm",
        "transportMediumName":"Pkw",
        "transportMediumFuel":"PHEV_OTTO",
        "transportMediumSize":"LARGE","transportMediumId":152
    },
    {
        "transportMediumEntity":{
            "transportMediumId":153,
            "transportMediumFileName":"Pkw_Diesel_mittel_DE_2020_Basis.htm.htm",
            "transportMediumName":"Pkw",
            "transportMediumSize":"MEDIUM",
            "transportMediumFuel":"DIESEL",
            "transportMediumConsumption":0.13505
        },
        "transportMediumConsumption":0.13505,
        "transportMediumFileName":"Pkw_Diesel_mittel_DE_2020_Basis.htm.htm",
        "transportMediumName":"Pkw",
        "transportMediumFuel":"DIESEL",
        "transportMediumSize":"MEDIUM",
        "transportMediumId":153
    },
    ...
]
```