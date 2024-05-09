# Was ist eine Gruppenemission?
Wir bieten die Option Emissionen einer [Gruppe](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs) zu speichern. Eine Gruppenemission stellt dabei die Emission dieser Reisegruppe auf einer gewählten Route dar und wird zur Berechnung der Emissionswertung genutzt. <br>
Die Emissionswertung kann in Zukunft für ein Prämienprogramm genutzt werden. Aktuell besteht noch keine Möglichkeit zur Validierung dieser Emissionen und beruht auf Vertrauen in den Nutzer. <br> <br>

> Dieser Seite ist aktuell in Bearbeitung und unterliegt Änderungen. Kein Anspruch auf inhaltliche Vollständigkeit

## Datenbank-Entität

private long ;
    private String ;
    private String ;
    private boolean ;

    //private long groupEmissionTransportMediumId;

    @ManyToOne
    @JoinColumn(name = "transportMediumId")
    private TransportMediumEntity ;

    @ManyToOne
    @JoinColumn(name = "groupId")
    private GroupEntity ;
    private double groupEmission;
    private double groupEmissionScore;
    private Date groupEmissionCreateDate;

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

## Als Request-Objekt (GroupEmissionRequestDTO)
Dieses DTO wird beim Speichern von Gruppenemissionen eingesetzt. (POST /api/groupEmission)
Ein GroupEmissionRequestDTO hat folgende Eigenschaften;
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| startLocation| String | Ursprung der Route | "Magdeburg" |
| endLocation| String | Destination der Route | "Wernigerode" |
| distance| Double | Länge der Route in Kilometern | 80.0 |
| transportMediumDTO | [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | Verwendetes Transportmedium | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-objekt) |
| groupEmissionDTO | [GroupEmissionDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt#als-untergeordnetes-request-objekt-groupemissiondto) | Reisegruppe und CO2 Emission | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt#beispiel-objekt-1) |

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

## Als untergeordnetes Request-Objekt (GroupEmissionDTO)
Dieses DTO wird beim Speichern von Gruppenemissionen eingesetzt. (POST /api/groupEmission) und wird von GroupEmissionRequestDTO eingesetzt.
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

## Als Response-Objekt (GroupEmissionResponseDTO)

Eine Gruppenemission hat folgende Eigenschaften:

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupEmissionId| Integer | Identifikationsnummer der Gruppenemission | 100 |
| groupEmissionStartLocation | String | Startort der Route | "Wernigerode" |
| groupEmissionEndLocation | String | Zielort der Route | "Magdeburg" |
| groupEmissionCustomTransportMedium | Boolean | Ob ein personalisiertes Transportmedium genutzt wurde | false |
| groupEmissionTransportMediumId | String | Zielort der Route | 211 |
| group | [GroupResponseDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs#groupresponsedto) | Gruppe für welche die Emission gespeichert wird | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs#beispiel-objekt) |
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