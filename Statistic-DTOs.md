# Was sind Statistiken?
Um die Nutzung und die Ergebnisse des CO2-Rechners auswerten zu können, speichern wir relevante Daten ab, welche über den [Statistik-Endpunkt](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint) abgefragt werden können.
<br> <br>

## Datenbank-Entität

Für die Statistiken werden keine eigenen Datenbankentitäten verwendet. Stattdessen werden [Group](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs)- und [GroupEmission-Entities](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs) verwendet.

## StatisticTimeframe
Diese Enum-Konstanten werden zur Beschreibung des von der Statistik umfassten Zeitraums genutzt.
Folgende Zeiträume können verwendet werden:

| KEY    | Alias | Statistiken umfassen nur Daten, welche... |
|--------|---------------|-------|
| TODAY | today | **heute** gespeichert wurden |
| WEEK | week | **diese Woche** gespeichert wurden |
| MONTH | month | **diesen Monat** gespeichert wurden |
| YEAR | year | **dieses Jahr** gespeichert wurden |
| TOTAL | total | **dieses Jahrhundert** gespeichert wurden |

## AggregationStatisticDTO
Übermittelt Statistiken im Bezug auf Emissionen, Routen und Gruppen.
<br>
Als Rückgabeobjekt bei API-Abrufen (bspw. [GET api/private/statistics/emissions/aggregation](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| total | [TotalAggregationDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#totalaggregationdto) | DTO welches kumulierte Werte enthält | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#beispiel-objekt-1) |
| average| [AverageAggregationDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#averageaggregationdto)| DTO welches durchschnittliche Werte enthält | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#beispiel-objekt-2) |

#### Beispiel Objekt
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

## TotalAggregationDTO
Übermittelt Totale-Statistiken im Bezug auf Emissionen, Routen und Gruppen.
<br>
Als untergeordnetes Rückgabeobjekt bei API-Abrufen (bspw. [GET api/private/statistics/emissions/aggregation](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| calculations | Long | Anzahl an durchgeführten Berechnungen | 10 |
| emission | Double | Kumulierte CO2-Emission (alle Berechnungen) | 500.0 |
| distance | Double | Kumulierte Routenlänge (alle Berechnungen) | 751400.0 |
| score| Double | Kumulierte Bewertung (alle Berechnungen) | 384.5 |
| groups | Long | Anzahl gespeicherter Gruppen | 3 |
| groupSize | Long | Kumulierte Gruppengröße (alle Gruppen) | 9 |

#### Beispiel Objekt
```json
"totalAggregationDTO": {
   "calculations": 10,
   "emission": 500.0,
   "distance": 751400.0,
   "score": 384.5,
   "groups": 3,
   "groupSize": 9
}
```

## AverageAggregationDTO
Übermittelt Durchschnitts-Statistiken im Bezug auf Emissionen, Routen und Gruppen.
<br>
Als untergeordnetes Rückgabeobjekt bei API-Abrufen (bspw. [GET api/private/statistics/emissions/aggregation](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| emission | Double | Durchschnittliche CO2-Emission (über alle Berechnungen) | 50.0 |
| distance | Double | Durchschnittliche Routenlänge (über alle Berechnungen) | 75140.0 |
| score | Double | Durchschnittliche Bewertung (über alle Berechnungen) | 38.45 |
| groupSize | Double | Durchschnittliche Gruppengröße (über alle Gruppen) | 3 |

#### Beispiel Objekt
```json
"averageAggregationDTO":{
   "emission": 50.0,
   "distance": 75140.0,
   "score": 38.45,
   "groupSize": 3
}
```

## DistanceStatisticDTO
Übermittelt Statistiken im Bezug zu berechneten Routen, Start- und Zielorten.
<br>
Als Rückgabeobjekt bei API-Abrufen (bspw. [GET api/private/statistics/emissions/aggregation](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| averageDistance | Double | Durchschnittliche Routenlänge (über alle Berechnungen) | 75140.0 |
| origins | Array of [LocationUsageDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#locationusagedto)| Array von LocationUsageDTOs, welche die Nutzung von  | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Statistic-DTOs#beispiel-objekt-4) |

#### Beispiel Objekt
```json
"distanceStatisticsDTO": {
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

## LocationUsageDTO
Übermittelt Statistiken im Bezug zu Ortschaften und deren Nutzung als Start- oder Zielort.
<br>
Als untergeordnetes Rückgabeobjekt bei API-Abrufen (bspw. [GET api/private/statistics/emissions/aggregation](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| location | String | wörtlich angegebener Ort | "Wernigerode" |
| amount | Long | Anzahl an Nutzungen dieser exakten location | 69 |

#### Beispiel Objekt
```json
"locationUsageDTO": {
   "location": "Wernigerode",
   "amount": 69
}
```

## TransportMediumUsageDTO
Übermittelt Statistiken im Bezug zu Transportmedien und deren Nutzung.
<br>
Als Rückgabeobjekt bei API-Abrufen (bspw. [GET api/private/statistics/emissions/aggregation](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| transportMedium | [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | Das TransportMedium dessen Nutzung beschrieben wird | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-objekt) |
| amount | Long | Anzahl an Nutzungen dieses exakten TransportMediums | 42 |

#### Beispiel Objekt
```json
"locationUsageDTO": 
   "transportMedium": {
      "transportMediumName": "CAR",
      "transportMediumSize": "LARGE",
      "transportMediumFuel": "PETROL",
      "transportMediumFuelConsumption": 5.2
   },
   "amount": 42
}
```