Dieser API Endpunkt stellt Funktionen zur Berechnung der CO2-Emission zur Verfügung.
Nachfolgender Artikel erfordert Kenntnis über das [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs)-Objekt.

🌐 http://217.160.66.229:8080/api/emission

> ⚠️ Diese Dokumentation ist veraltet und wird aktuell überarbeitet. Informationen zum aktuellen Stand des Endpunkts sind in diesem [Pull-Request](https://github.com/INF23Team/backend_co2-hs-harz/pull/4) beschrieben.

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| POST   | /api/emission         | Berechnet den CO<sub>2</sub> Ausstoß für ein Transportmedium zwischen Start- und Zielort | [EmissionsCalculationRequestDTO](#beispiel-request-body)    | [EmissionsCalculationResponseDTO](#beispiel-response-body) |
| POST   | /api/emission/kids    | Berechnet den CO<sub>2</sub> Ausstoß für verschiedene Transportmedien zwischen Start- und Zielort | [EmissionsCalculationRequestDTO](#beispiel-request-body)    | [EmissionCalculationKidsResponseDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint#beispiel-response-body-1)-Array |


# POST /api/emission
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.
Der Endpunkt berechnet die CO2-Emission für ein [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs) auf einer festgelegten Route.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Folgende Wertepaare werden im Request Body benötigt (siehe [EmissionsCalculationRequestDTO](https://github.com/matteoklee/co2_hs-harz/wiki/EmissionCalculation-DTOs#emissioncalculationrequestdto)):

| KEY              | Type   | Beschreibung                            | Beispiele             |
|:----------------:|:------:|----------------------------------------|-----------------------|
|startLocation     | String | Name des Startorts                     | "Magdeburg"           |
|endLocation       | String | Name des Zielorts                      | "Wernigerode"         |
|transportMediumDTO| [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | Das zu verwendende TransportMedium | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-request-objekt) |

<br>

#### Beispiel Request Body:

> ℹ️ Für `transportMediumSize` und `transportMediumFuel` kann sowohl die ID, als auch der Bezeichner verwendet werden

```json
"EmissionsCalculationRequestDTO":
{
    "startLocation":"Magdeburg",
    "endLocation":"Wernigerode",
    "transportMediumDTO":{
        "transportMediumName":"Pkw", 
        "transportMediumSize":"medium",  
        "transportMediumFuel":1,
        "transportMediumFuelConsumption":20.0 
    }
}
```

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** ein [EmissionCalculationResponseDTO](https://github.com/matteoklee/co2_hs-harz/wiki/EmissionCalculation-DTOs#emissioncalculationresponsedto) mit der errechneten CO2-Emission, der Routenlänge, sowie einige weitere Berechnungen zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| emission   | Double  | Co2-Emission in KG | 39.746796 |
| distance | Double  | Routenlänge in Meter | 83854.0 |
| yearsToBind | Double  | Anzahl der Jahre, bis 1 Baum diese Menge Co2 aufgenommen hätte | 3.17974368  |
| neededTrees | Double  | Anzahl benötigter Bäume, um C02 in 1 Jahr aufzunehmen | 4  |

#### Beispiel Response Body
```json
"EmissionsCalculationResponseDTO":
{
    "emission": 39.746796,
    "distance": 83854.0,
    "yearsToBind": 3.17974368,
    "neededTrees": 4
}
```

---

# POST /api/emission/kids
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.
Der Endpunkt berechnet eine Liste an CO2-Emissionen für verschiedene [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs) auf einer festgelegten Route.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Folgende Wertepaare werden im Request Body benötigt (siehe [EmissionsCalculationRequestDTO](https://github.com/matteoklee/co2_hs-harz/wiki/EmissionCalculation-DTOs#emissioncalculationrequestdto)):

| KEY              | Type   |Beschreibung                            | Beispiele             |
|:----------------:|:------:|----------------------------------------|-----------------------|
|startLocation     | String | Name des Startorts                     | "Magdeburg"           |
|endLocation       | String | Name des Zielorts                      | "Wernigerode"         |
|transportMediumDTO| [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | Das verwendete Transportmedium | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-request-objekt) |

<br>

#### Beispiel Request Body:

> ℹ️ Für `transportMediumSize` und `transportMediumFuel` kann sowohl die ID, als auch der Bezeichner verwendet werden

```json
"EmissionsCalculationRequestDTO":
{
    "startLocation":"Magdeburg",
    "endLocation":"Wernigerode",
    "transportMediumDTO":{
        "transportMediumName":"Pkw", 
        "transportMediumSize":"medium",  
        "transportMediumFuel":1 
    }
}
```

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste von [EmissionCalculationKidsResponseDTO](https://github.com/matteoklee/co2_hs-harz/wiki/EmissionCalculation-DTOs#emissioncalculationkidsresponsedto) mit den errechneten CO2-Emission, der Routenlänge, sowie einigen weiteren Berechnungen pro [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs) zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| transportMediumDTO | [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | TransportMedium für welches die Berechnung gilt  | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-objekt) |
| emission   | Double  | Co2-Emission in KG | 12.23178298 |
| distance | Double  | Routenlänge in Meter | 83854.0 |
| yearsToBind | Double  | Anzahl der Jahre, bis 1 Baum diese Menge Co2 aufgenommen hätte | 0.9785426384  |
| neededTrees | Double  | Anzahl benötigter Bäume, um C02 in 1 Jahr aufzunehmen | 1  |

#### Beispiel Response Body
```json
[
    {
        "transportMediumDTO": {
            "transportMediumName": "Pkw",
            "transportMediumSize": "mittel",
            "transportMediumFuel": "Otto",
            "transportMediumFuelConsumption": null
        },
        "emission": 12.23178298,
        "distance": 83854.0,
        "yearsToBind": 0.9785426384,
        "neededTrees": 1
    },
    {
        "transportMediumDTO": {
            "transportMediumName": "Pkw",
            "transportMediumSize": "mittel",
            "transportMediumFuel": "Diesel",
            "transportMediumFuelConsumption": null
        },
        "emission": 11.3244827,
        "distance": 83854.0,
        "yearsToBind": 0.905958616,
        "neededTrees": 1
    },
   ...
]
```