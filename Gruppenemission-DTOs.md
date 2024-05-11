# Was ist eine Gruppenemission?
Wir bieten die Option Emissionen einer [Gruppe](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs) zu speichern. Eine Gruppenemission stellt dabei die Emission dieser Reisegruppe auf einer gewählten Route dar und wird zur Berechnung der Emissionswertung genutzt. <br>
Die Emissionswertung kann in Zukunft für ein Prämienprogramm genutzt werden. Aktuell besteht noch keine Möglichkeit zur Validierung dieser Emissionen und beruht auf Vertrauen in den Nutzer. <br> <br>

## Datenbank-Entität

Ein GroupEmissionEntity hat folgende Eigenschaften:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupEmissionId | Long | Identifikationsnummer | 1 |
| groupEmissionStartLocation | String | Startpunkt der Route | "Magdeburg" |
| groupEmissionEndLocation | String | Endpunkt der Route | "Wernigerode" |
| groupEmissionDistance | Double | Länge der Route in km | 120.3 |
| groupEmissionCustomTransportMedium | Boolean | Ob ein personalisiertes Transportmedium verwendet wurde | false |
| groupEmissionTransportMedium | [TransportMediumEntity](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#datenbank-entit%C3%A4t) | Genutztes Transportmedium | -- |
| group| [GroupEntity](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs#datenbank-entit%C3%A4t) | Gruppe | -- |
| groupEmission | Double | CO2 Emission | 36.7 |
| groupEmissionScore | Double | Bewertung | -10 |
| groupEmissionCreateDate | Date | Erstellungszeitpunkt | 06.05.2024 13:37:00 |

## GroupEmissionRequestDTO
Als Anfrageobjekt bei API-Abrufen (bspw. POST [/api/groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#post-apigroupemission)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| startLocation| String | Ursprung der Route | "Magdeburg" |
| endLocation| String | Destination der Route | "Wernigerode" |
| distance| Double | Länge der Route in Kilometern | 80.0 |
| transportMediumDTO | [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | Verwendetes Transportmedium | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-objekt) |
| groupEmissionDTO | [GroupEmissionDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#als-untergeordnetes-request-objekt-groupemissiondto) | Reisegruppe und CO2 Emission | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#beispiel-objekt-1) |

#### Beispiel Objekt

```json
{
   "startLocation": "Magdeburg",
   "endLocation": "Wernigerode",
   "distance": 80.0,
   "transportMediumDTO":
   {
      "transportMediumName": "CAR",
      "transportMediumSize": "LARGE",
      "transportMediumFuel": "PETROL",
      "transportMediumFuelConsumption": 5.2
   },
   "groupEmissionDTO":
   {
      "groupEmission": 37.789958586960005,
      "groupEmissionNickName": "Test",
      "groupEmissionPassPhrase": "1234",
      "groupEmissionSize": 3
   }
}
```

## GroupEmissionDTO
Als untergeordnetes Anfrageobjekt bei API-Abrufen (bspw. [/api/groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#post-apigroupemission)) und wird von GroupEmissionRequestDTO verwendet:

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupEmission | Double | Ausgestoßene Menge CO2 in Kilogramm | 37.78 |
| groupEmissionNickName | String | Einzigartiger Name der Gruppe | "Die Harzer" |
| groupEmissionPassPhrase | String | Geheime Zeichenkette für Identitätsverifikation | "1234" |
| groupEmissionSize | Integer | Anzahl Reisende in der Gruppe | 3 |


#### Beispiel Objekt
```json
{
   "groupEmission": 37.78,
   "groupEmissionNickName": "Die Harzer",
   "groupEmissionPassPhrase": "1234",
   "groupEmissionSize": 3
}
```

## GroupEmissionResponseDTO

Als Rückgabeobjekt bei API-Abrufen (bspw. GET [/api/privategroupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#get-apiprivategroupemission)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupEmissionId| Integer | Identifikationsnummer der Gruppenemission | 100 |
| groupEmissionStartLocation | String | Startort der Route | "Wernigerode" |
| groupEmissionEndLocation | String | Zielort der Route | "Magdeburg" |
| groupEmissionDistance | Double | Länge der Route in Kilometern | 187 |
| groupEmissionCustomTransportMedium | Boolean | Ob ein personalisiertes Transportmedium genutzt wurde | false |
| groupEmissionTransportMediumId | Long | Identifikationsnummer des verwendeten Transportmediums | 211 |
| groupId | Long | Identifikationsnummer der zugehörigen [Gruppe](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs) | 42 |
| groupEmission | Double | Ausgestoßene Menge CO2 in Kilogramm | 37 |
| groupEmissionScore | Double | Emissionswertung | 75.8 |
| groupEmissionCreateDate| Date| Zeitstempel der Speicherung | "2023-12-07T18:02:11.483+00:00" |

#### Beispiel Objekt
```json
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
```