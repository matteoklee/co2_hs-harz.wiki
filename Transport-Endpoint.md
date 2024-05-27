Dieser API Endpunkt stellt Funktionen zur Abfrage der [Transportmedien](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) zur Verfügung.
Für nähere Informationen zum Objekt `TransportMedium` siehe [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium)

> 🌐 http://217.160.66.229:8080/api/transport

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | /api/transport        | Gibt Liste aller verfügbaren [Transportmedien](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) zurück | - | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body)
| GET    | /api/private/transport/csv | Exportierte eine CSV-Datei mit allen gespeicherten TransportMedien | - | CSV-File
| GET    | /api/transport/size        | Gibt Liste aller verfügbaren [Größen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe) zurück | - | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body-1)
| GET    | /api/transport/size/{id}   | Gibt Liste aller verfügbaren [Größen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe)-Varianten für ein spezifisches [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) mit `transportMediumName=id`  zurück | - | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body-2)
| GET    | /api/transport/fuel        | Gibt Liste aller verfügbaren [Treibstoffe](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff) zurück | - | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body-3)
| GET    | /api/transport/fuel/{id}   | Gibt Liste aller verfügbaren [Treibstoff](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff)-Varianten für ein spezifisches [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) mit `transportMediumName=id`  zurück | - | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body-4)

---

# GET /api/transport
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Diese Methode erfordert keinen Request-Body.

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen verfügbaren Transportmedien zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON Array  | Liste aller verfügbarer Transportmedien    | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint/_edit#beispiel-response-body)  |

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

---

# GET /api/private/transport/csv
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Zur Autorisation wird ein gültiger JWT-Bearer-Token benötigt.
Folgende Header Values werden erwartet:

| Key | Value | Beispiel |
|:---:|-------|----------|
| Authorization | Bearer ... | "Bearer eyJh...xkuA" |

### Body
Diese Methode erfordert keinen Request-Body

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code 200 - OK eine CSV-Datei mit allen gespeicherten Transportmedien zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code 401 - Unauthorized zurückgegeben.

### Response Body

Es wird eine CSV-Datei mit allen gespeicherten [Transportmedien](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#datenbank-entit%C3%A4t) zurückgegeben

---

# GET /api/transport/size
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Diese Methode erfordert keinen Request-Body.

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen verfügbaren [TransportMedium-Größen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe) zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON Array  | Liste aller verfügbarer [Größen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe)    | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body-1)  |

#### Beispiel Response Body
```json
[
   {
      "transportMediumSizeId":0,
      "transportMediumSizeName":"DEFAULT",
      "transportMediumSizeAliases":
         [
            "default"
         ]
   },
   {
      "transportMediumSizeId":1,
      "transportMediumSizeName":"SMALL",
      "transportMediumSizeAliases":
         [
            "klein",
            "small"
         ]
   },
   {
      "transportMediumSizeId":2,
      "transportMediumSizeName":"MEDIUM",
      "transportMediumSizeAliases":
         [
            "mittel",
            "medium"
         ]
   },
   {
      "transportMediumSizeId":3,
      "transportMediumSizeName":"LARGE",
      "transportMediumSizeAliases":
         [
            "gross",
            "large"
         ]
   }
]
```

---

# GET /api/transport/size{id}
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Path Parameters
| Parameter | Typ      | Beschreibung          | Beispiel    |
|:---------:|:--------:|-----------------------|-------------|
| id        | String/Integer | Name oder ID des geforderten [TransportMediums](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) | car |

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Diese Methode erfordert keinen Request-Body.

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen, für dieses TransportMedium verfügbaren [Größen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe) zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON Array | Liste aller verfügbarer [Größen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe) für dieses TransportMedium   | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body-2)  |

#### Beispiel Response Body
```json
[
   {
      "transportMediumSizeId":1,
      "transportMediumSizeName":"SMALL",
      "transportMediumSizeAliases":
         [
            "klein",
            "small"
         ]
   },
   {
      "transportMediumSizeId":2,
      "transportMediumSizeName":"MEDIUM",
      "transportMediumSizeAliases":
         [
            "mittel",
            "medium"
         ]
   },
   {
      "transportMediumSizeId":3,
      "transportMediumSizeName":"LARGE",
      "transportMediumSizeAliases":
         [
            "gross",
            "large"
         ]
   }
]
```

---

# GET /api/transport/fuel
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Diese Methode erfordert keinen Request-Body.

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen verfügbaren [Treibstoffen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff) zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON Array  | Liste aller verfügbarer [Treibstoffe](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff)    | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body-3)  |

#### Beispiel Response Body
```json
[
   {
      "transportMediumFuelId":1,
      "transportMediumFuelAliases":
         [
            "Otto",
            "Petrol",
            "Benzin"
         ],
      "transportMediumFuelName":"PETROL"
   },
   {
      "transportMediumFuelId":2,
      "transportMediumFuelAliases":
         [
            "Diesel"
         ],
      "transportMediumFuelName":"DIESEL"
   }
]
```

---

# GET /api/transport/fuel{id}
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Path Parameters
| Parameter | Typ      | Beschreibung          | Beispiel    |
|:---------:|:--------:|-----------------------|-------------|
| id        | String/Integer | Name oder ID des geforderten [TransportMediums](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) | zug |

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Diese Methode erfordert keinen Request-Body.

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen, für dieses TransportMedium verfügbaren [Treibstoffen](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff) zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON Array | Liste aller verfügbarer [Treibstoffe](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff) für dieses TransportMedium   | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body-4)  |

#### Beispiel Response Body
```json
[
   {
      "transportMediumFuelId":2,
      "transportMediumFuelAliases":
         [
            "Diesel"
         ],
      "transportMediumFuelName":"DIESEL"
   }, 
   {
      "transportMediumFuelId":5,
      "transportMediumFuelAliases":
         [
            "Elektro",
            "Electric"
         ],
      "transportMediumFuelName":"ELECTRIC"
   }
]
```