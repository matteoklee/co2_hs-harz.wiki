# Was ist eine Gruppenemission?
Wir bieten die Option Emissionen einer [Gruppe](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppen-Objekt) zu speichern. Eine Gruppenemission stellt dabei die Emission dieser Reisegruppe auf einer gewählten Route dar und wird zur Berechnung der Emissionswertung genutzt. <br>
Die Emissionswertung kann in Zukunft für ein Prämienprogramm genutzt werden. Aktuell besteht noch keine Möglichkeit zur Validierung dieser Emissionen und beruht auf Vertrauen in den Nutzer. <br> <br>

> ⚠️ Diese Dokumentation ist veraltet.

## Als Request-Objekt (groupEmissionDTO)

Ein GroupEmissionDTO hat folgende Eigenschaften:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupNickName | String | Einzigartiger Name der Gruppe | "Die Harzer" |
| groupPassPhrase | String | Geheime Zeichenkette für Identitätsverifikation | "1234" |
| groupSize | Integer | Anzahl Reisende in der Gruppe | 4 |
| groupEmission | Double | Ausgestoßene Menge CO2 in Kilogramm | 37 |

#### Beispiel Objekt
```json
{
   "groupEmission": 37.789958586960005,
   "groupEmissionNickName": "Test",
   "groupEmissionPassPhrase": "1234",
   "groupEmissionSize": 3
}
```

## Als Response-Objekt

Eine Gruppenemission hat folgende Eigenschaften:

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupEmissionId| Integer | Identifikationsnummer der Gruppenemission | 100 |
| groupEmissionStartLocation | String | Startort der Route | "Wernigerode" |
| groupEmissionEndLocation | String | Zielort der Route | "Magdeburg" |
| groupEmissionCustomTransportMedium | Boolean | Ob ein personalisiertes Transportmedium genutzt wurde | false |
| groupEmissionTransportMediumId | String | Zielort der Route | 211 |
| group | [Gruppe](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppen-Objekt) | Gruppe für welche die Emission gespeichert wird | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppen-Objekt#beispiel-objekt) |
| groupEmission | Double | Ausgestoßene Menge CO2 in Kilogramm | 37 |
| groupEmissionScore | Double | Emissionswertung | 0.0 |
| groupEmissionTransportMediumId | String | Zeitstempel der Speicherung | "2023-12-07T18:02:11.483+00:00" |

#### Beispiel Objekt
```json
{
   "groupEmissionId": 8,
   "groupEmissionStartLocation": "Goslar",
   "groupEmissionEndLocation": "Berlin",
   "groupEmissionCustomTransportMedium": false,
   "groupEmissionTransportMediumId": 211,
   "group": {
      "groupId": 3,
      "groupNickName": "Test",
      "groupPassPhrase": "1234",
      "groupSize": 3
   }
   "groupEmission": 37.789958586960005,
   "groupEmissionScore": 0.0,
   "groupEmissionCreateDate": "2023-12-07T18:02:11.483+00:00"
}
```