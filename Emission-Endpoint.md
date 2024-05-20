Dieser API Endpunkt stellt Funktionen zur Berechnung der CO2-Emission zur Verfügung.
Nachfolgender Artikel erfordert Kenntnis über das [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs)-Objekt.

🌐 http://217.160.66.229:8080/api/emission

> ⚠️ Diese Dokumentation ist veraltet und wird aktuell überarbeitet. Informationen zum aktuellen Stand des Endpunkts sind in diesem [Pull-Request](https://github.com/INF23Team/backend_co2-hs-harz/pull/4) beschrieben.

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| POST   | /api/emission         | Berechnet den CO<sub>2</sub> Ausstoß für ein Transportmedium zwischen Start- und Zielort | [JSON](#beispiel-request-body)    | [JSON]() |
| POST   | /api/emission/kids    | Berechnet den CO<sub>2</sub> Ausstoß für verschiedene Transportmedien zwischen Start- und Zielort | [JSON](#beispiel-request-body)    | [JSON]() |


# POST /api/emission
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.
Der Endpunkt berechnet die CO2-Emission für ein [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs) auf einer festgelegten Route.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Folgende Wertepaare werden im Request Body benötigt (siehe [EmissionsCalculationRequestDTO](https://github.com/matteoklee/co2_hs-harz/wiki/EmissionCalculation-DTOs#emissioncalculationrequestdto)):

| KEY              | Type   | Default      |Beschreibung                            | Beispiele             |
|:----------------:|:------:|--------------|----------------------------------------|-----------------------|
|startLocation     | String | -            | Name des Startorts                     | "Magdeburg"           |
|endLocation       | String | -            | Name des Zielorts                      | "Wernigerode"         |
|transportMediumDTO| JSON   | -            | Das zu verwendende [Transportmedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs) | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-request-objekt) |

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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** ein DTO mit der errechneten CO2-Emission, der Routenlänge, sowie einige weitere Berechnungen zurückgeben.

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


# POST /api/emission
Berechnet die CO2-Emission für die Strecke zwischen zwei Orten für ein bestimmtes Transportmedium
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Diese Methode erwartet keine besonderen Header

### Body


<br>

#### Beispiel Request Body:

> ℹ️ Für `transportMediumSize` und `transportMediumFuel` kann sowohl die ID, als auch der Bezeichner verwendet werden

```json
{
    "startLocation":"Magdeburg",
    "endLocation":"Wernigerode",
    "transportMediumDTO":{
        "transportMediumName":"Pkw", 
        "transportMediumSize":"gross",  
        "transportMediumFuel":2 
    }
}
```



<br>

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** die CO2-Emission in Kilogramm zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| co2              | double  | Ausgestoßene CO2 Equivalente in kg    | 31.4159  |

# POST /api/emission
Berechnet die CO2-Emission für die Strecke zwischen zwei Orten für ein bestimmtes Transportmedium
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Diese Methode erwartet keine besonderen Header

### Body
Folgende Wertepaare werden im Request Body benötigt:

| KEY              | Type   | Default      |Beschreibung                            | Beispiele             |
|:----------------:|:------:|--------------|----------------------------------------|-----------------------|
|startLocation     | String | -            | Name des Startorts                     | "Magdeburg"           |
|endLocation       | String | -            | Name des Zielorts                      | "Wernigerode"         |
|transportMediumDTO| JSON   | -            | Das zu verwendende [Transportmedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs) | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-request-objekt) |

<br>

#### Beispiel Request Body:

> ℹ️ Für `transportMediumSize` und `transportMediumFuel` kann sowohl die ID, als auch der Bezeichner verwendet werden

```json
{
    "startLocation":"Magdeburg",
    "endLocation":"Wernigerode",
    "transportMediumDTO":{
        "transportMediumName":"Pkw", 
        "transportMediumSize":"gross",  
        "transportMediumFuel":2 
    }
}
```

<br>

---

<br>

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** die CO2-Emission in Kilogramm zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| co2              | double  | Ausgestoßene CO2 Equivalente in kg    | 31.4159  |