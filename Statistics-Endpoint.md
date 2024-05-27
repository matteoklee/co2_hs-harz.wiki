Dieser API Endpunkt stellt Funktionen zur Abfrage von Anwendungsstatistiken zur Verfügung.

> 🌐 http://217.160.66.229:8080/api/private/statistics

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | .../statistics/emissions | Gibt eine blätterbare Liste von gespeicherten [GroupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#groupemissionresponsedto)-Objekten zurück | - | [JSON]()
| GET    | .../statistics/emissions/aggregation | Gibt Aggregations-Statistiken (Summen und Durchschnitte) im Bezug zu den gespeicherten [GroupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#groupemissionresponsedto)-Objekten zurück | - | [JSON]()
| GET    | .../statistics/emissions/transport | Gibt eine Liste mit den meistgenutzten [TransportMedien](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs) zurück | - | [JSON]()
| GET    | .../statistics/emissions/distance| Gibt eine Liste mit den meistgenutzten Start- und Zielorten zurück | - | [JSON]()
| GET    | .../statistics/visits | Gibt eine blätterbare Liste der gespeicherten [VisitorStats](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs) zurück | - | [JSON]()
| GET    | .../statistics/visits/stats | Gibt eine blätterbare Liste der gespeicherten [(generischen) Stats](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs) zurück | - | [JSON]()
---

# GET /api/private/statistics/emissions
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

### Request Parameters
Folgende Request-Parameter können der URL angehangen werden:

| KEY              | Type    | Required | Default |Beschreibung           | Beispiele                |
|:----------------:|:-------:|----|-----|-----------------------|--------------------------|
| timeframe | [StatisticTimeframe](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#statistictimeframe) | Nein | TOTAL | Von den Statistiken zu umfasstender Zeitraum | today |
| groupId | Long | Nein | null | ID der Gruppe, nach welcher gefiltert werden soll (null = alle Gruppen) | 1 |
| page | Integer | Nein | 0 | Seitenindex | 1 |
| amount | Integer | Nein | 50 | Anzahl der Einträge pro Seite | 200 |

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** die geforderte Seite mit der definierten Länge der GroupEmission-Liste zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.
Wenn page < 0 oder amount < 1 ist, sowie wenn die Gruppe mit der gegebenen ID nicht gefunden werden konnte, wird Response Code **400 - Bad Request** mit einer entsprechenden Fehlernachricht zurückgegeben 

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | Array of [GroupEmissionResponseDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#groupemissionresponsedto) | Listenseite der gespeicherten GroupEmission-Objekte | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#beispiel-objekt-2)  |

#### Beispiel Response Body
```json
[
    {
      "groupEmissionId": 8,
      "groupEmissionStartLocation": "Goslar",
      "groupEmissionEndLocation": "Berlin",
      "groupEmissionDistance": 275
      "groupEmissionCustomTransportMedium": false,
      "groupEmissionTransportMediumId": 211,
      "group": {
         "groupId": 3,
         "groupNickName": "Test",
         "groupPassPhrase": "1234",
         "groupSize": 3
      }
      "groupEmission": 40.12,
      "groupEmissionScore": 69.0,
      "groupEmissionCreateDate": "2023-12-07T18:02:11.483+00:00"
   }
]
```
---

# GET /api/private/statistics/aggregation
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

### Request Parameters
Folgende Request-Parameter können der URL angehangen werden:

| KEY              | Type    | Required | Default |Beschreibung           | Beispiele                |
|:----------------:|:-------:|----|-----|-----------------------|--------------------------|
| timeframe | [StatisticTimeframe](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#statistictimeframe) | Nein | TOTAL | Von den Statistiken zu umfasstender Zeitraum | today |
| groupId | Long | Nein | null | ID der Gruppe, nach welcher gefiltert werden soll (null = alle Gruppen) | 1 |

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** ein [AggregationStatisticsDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#aggregationstatisticdto) mit den geforderten Summen- und Durchschnittsstatistiken zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.
Wenn die Gruppe mit der gegebenen ID nicht gefunden werden konnte, wird Response Code **400 - Bad Request** mit einer entsprechenden Fehlernachricht zurückgegeben 

### Response Body
Siehe [AggregationStatisticsDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#aggregationstatisticdto).

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| total | [TotalAggregationDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#totalaggregationdto) | DTO welches kumulierte Werte enthält | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#beispiel-objekt-1) |
| average| [AverageAggregationDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#averageaggregationdto)| DTO welches durchschnittliche Werte enthält | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#beispiel-objekt-2) |

#### Beispiel Response Body
```json
"aggregationStatisticsDTO": {
   "total": {
      "calculations": 10,
      "emission": 500.0,
      "distance": 751400.0,
      "score": 384.5,
      "groups": 3,
      "groupSize": 9
   },
   "average":{
      "emission": 50.0,
      "distance": 75140.0,
      "score": 38.45,
      "groupSize": 3
   }
}
```

---

# GET /api/private/statistics/emissions/transport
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

### Request Parameters
Folgende Request-Parameter können der URL angehangen werden:

| KEY              | Type    | Required | Default |Beschreibung           | Beispiele                |
|:----------------:|:-------:|----|-----|-----------------------|--------------------------|
| timeframe | [StatisticTimeframe](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#statistictimeframe) | Nein | TOTAL | Von den Statistiken zu umfasstender Zeitraum | today |
| groupId | Long | Nein | null | ID der Gruppe, nach welcher gefiltert werden soll (null = alle Gruppen) | 1 |
| topN | Integer | Nein | 5 | Anzahl der meistgenutzten TransportMedien (Länge der Ranking-Liste) | 10 |

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** die geforderte Liste der meistgenutzten Transportmedien (absteigend geordnet) zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.
Wenn topN < 1 ist oder wenn die Gruppe mit der gegebenen ID nicht gefunden werden konnte, wird Response Code **400 - Bad Request** mit einer entsprechenden Fehlernachricht zurückgegeben 

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | Array of [TransportMediumUsageDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#transportmediumusagedto) | Liste der meistgenutzen Transportmedien | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#beispiel-objekt-5)  |

#### Beispiel Response Body
```json
[
    {
      "transportMedium": {
         "transportMediumName": "CAR",
         "transportMediumSize": "LARGE",
         "transportMediumFuel": "PETROL",
         "transportMediumFuelConsumption": 5.2
      },
      "amount": 42
   },
   {
      "transportMedium": {
         "transportMediumName": "CAR",
         "transportMediumSize": "MEDIUM",
         "transportMediumFuel": "DIESEL",
         "transportMediumFuelConsumption": 4.8
      },
      "amount": 24
   },
   ...
]
```

---

# GET /api/private/statistics/emissions/distance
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

### Request Parameters
Folgende Request-Parameter können der URL angehangen werden:

| KEY              | Type    | Required | Default |Beschreibung           | Beispiele                |
|:----------------:|:-------:|----|-----|-----------------------|--------------------------|
| timeframe | [StatisticTimeframe](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#statistictimeframe) | Nein | TOTAL | Von den Statistiken zu umfasstender Zeitraum | today |
| groupId | Long | Nein | null | ID der Gruppe, nach welcher gefiltert werden soll (null = alle Gruppen) | 1 |
| topN | Integer | Nein | 5 | Anzahl der meistgenutzten TransportMedien (Länge der Ranking-Liste) | 10 |

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** die geforderte Liste der meistgenutzten Transportmedien (absteigend geordnet) zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.
Wenn topN < 1 ist oder wenn die Gruppe mit der gegebenen ID nicht gefunden werden konnte, wird Response Code **400 - Bad Request** mit einer entsprechenden Fehlernachricht zurückgegeben 

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| averageDistance | Double | Durchschnittliche Routenlänge in Metern | 75140.0 | 
| origins  | Array of [LocationUsageDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#locationusagedto) | Liste der meistgenutzen Startorte | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#beispiel-objekt-4)  |
| destinations | Array of [LocationUsageDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#locationusagedto) | Liste der meistgenutzen Zielorte | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#beispiel-objekt-4)  |

#### Beispiel Response Body
Siehe [DistanceStatisticDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#distancestatisticdto)
```json
{
   "averageDistance": 75140.0,
   "origins": [
      {
         "location": "Magdeburg",
         "amount": 53
      },
      {
         "location": "Berlin",
         "amount": 29
      }
   ],
   "destinations": [
      {
         "location": "Wernigerode",
         "amount": 69
      },
      {
         "location": "Goslar",
         "amount": 13
      }
   ]
}
```

---

# GET /api/private/statistics/visits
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

### Request Parameters
Folgende Request-Parameter können der URL angehangen werden:

| KEY              | Type    | Required | Default |Beschreibung           | Beispiele                |
|:----------------:|:-------:|----|-----|-----------------------|--------------------------|
| timeframe | [StatisticTimeframe](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#statistictimeframe) | Nein | TOTAL | Von den Statistiken zu umfasstender Zeitraum | today |
| page | Integer | Nein | 0 | Seitenindex | 1 |
| amount | Integer | Nein | 50 | Anzahl der Einträge pro Seite | 200 |

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** die geforderte Seite mit der definierten Länge der VisitorStats-Liste zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.
Wenn page < 0 oder amount < 1 ist, wird Response Code **400 - Bad Request** mit einer entsprechenden Fehlernachricht zurückgegeben 

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | Array of [VisitorStatsResponseDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#visitorstatsresponsedto) | Listenseite der gespeicherten VisitorStats-Objekte | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#beispiel-objekt-1)  |

#### Beispiel Response Body
```json
[
   {
      "id": 1,
      "timestamp": "2024-04-19T12:56:32.024+00:00",
      "visitorStats":[
         {
            "type": "ButtonClick",
            "name": "CalculateButton",
            "value": 42.0
         },
         {
            "type": "Calculator",
            "name": "UsesKidsVersion",
            "value": true
         }
      ]
   },
   ...
]
```

---

# GET /api/private/statistics/visits/stats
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

### Request Parameters
Folgende Request-Parameter können der URL angehangen werden:

| KEY              | Type    | Required | Default |Beschreibung           | Beispiele                |
|:----------------:|:-------:|----------|---------|-----------------------|--------------------------|
| type | String | Nein | null | Filter für Typ-Key der Statstik | "ButtonClick" |
| name | String | Nein | null | Filter für Name-Key der Statstik | "CalculateButton" |
| strict | Boolean | Nein | true | Definiert ob type, bzw. name im Vergleich mit den Daten identisch oder nur ähnlich sein müssen (true = identisch) | false |
| page | Integer | Nein | 0 | Seitenindex | 1 |
| amount | Integer | Nein | 50 | Anzahl der Einträge pro Seite | 200 |

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** die geforderte Seite mit der definierten Länge der Stats-Liste zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.
Wenn page < 0 oder amount < 1 ist, wird Response Code **400 - Bad Request** mit einer entsprechenden Fehlernachricht zurückgegeben 

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | Array of [GenericStatDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#genericstatdto) | Listenseite der gespeicherten Stat-Objekte | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#beispiel-objekt-2)  |

#### Beispiel Response Body
```json
[
   {
      "type": "ButtonClick",
      "name": "CalculateButton",
      "value": 42.0
   },
   {
      "type": "Calculator",
      "name": "UsesKidsVersion",
      "value": true
   }
]
```