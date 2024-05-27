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
| amount | Integer | Nein | 50 | Anzahl der Eintäge pro Seite | 200 |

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

# POST /api/private/register
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Zur Autorisation wird ein gültiger JWT-Bearer-Token benötigt.
Folgende Header Values werden erwartet:

| Key | Value | Beispiel |
|:---:|-------|----------|
| Authorization | Bearer ... | "Bearer eyJh...xkuA" |

### Body
Folgende Wertepaare werden im Request Body benötigt:

| KEY              | Type   | Default      |Beschreibung                            | Beispiele             |
|:----------------:|:------:|--------------|----------------------------------------|-----------------------|
| username | String | -            | Nutzername                     | "Max Mustermann"           |
| password | String | -            | Passwort des Nutzers           | "passwort"         |
| role | String | -            | Die Rolle des Nutzers | USER |

<br>

#### Beispiel Request Body:

> ℹ️ Für `password` sollte in jedem Fall ein **sicheres, zufallsgeneriertes** Passwort verwendet werden! Nutze ggf. einen [Online-Passwort-Generator](https://1password.com/password-generator/). Passwörter sollten entweder mit Stift und Papier, oder in einem [Passwortmanager](https://keepass.info/) gespeichert werden. Ein System zum Zurücksetzen von Passwörtern ist **nicht** vorgesehen und muss individuell von einem Admin durchgeführt werden!

```json
{
    "username":"Max Mustermann",
    "password":"passwort",
    "role":"USER"
}
```

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** das erzeugte Nutzerkonto (zensiert) zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON | Erzeugtes Nutzerkonto (zensiert) | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#beispiel-response-body-1)  |

#### Beispiel Response Body
```json
{
    "userId": 1,
    "username": "Max Mustermann",
    "password": "",
    "role": "USER"
}
```
