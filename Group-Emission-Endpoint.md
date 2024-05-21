Dieser API Endpunkt stellt Funktionen zur Speicherung und Abfrage von [Gruppenemissionen](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt) zur Verfügung.
Für nähere Informationen zum Objekt `Group` oder `GroupEmission` siehe [Gruppen Objekt](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppen-Objekt), bzw. [Gruppenemission Objekt](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt)

> 🌐 http://217.160.66.229:8080/api/groupEmission

> 🌐 http://217.160.66.229:8080/api/private/groupEmission

> ⚠️ Diese Dokumentation ist veraltet und wird aktuell überarbeitet. Informationen zum aktuellen Stand des Endpunkts sind in diesem [Pull-Request](https://github.com/INF23Team/backend_co2-hs-harz/pull/4) beschrieben.

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | /api/private/groupEmission       | Gibt Liste aller gespeicherten [Gruppenemissionen](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt) (anonymisiert) zurück | - | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#beispiel-response-body)
| POST    | /api/groupEmission        | Speichert eine neue [Gruppenemission](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt) in der Datenbank | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#beispiel-request-body) | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#beispiel-response-body-1) 

---

# GET /api/private/groupEmission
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen gespeicherten [Gruppenemissionen](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#groupemissionresponsedto) zurückgeben.

### Response Body

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupEmissionId| Integer | Identifikationsnummer der Gruppenemission | 100 |
| groupEmissionStartLocation | String | Startort der Route | "Wernigerode" |
| groupEmissionEndLocation | String | Zielort der Route | "Magdeburg" |
| groupEmissionDistance | Double | Länge der Route in Metern | 100000.0 |
| groupEmissionCustomTransportMedium | Boolean | Ob ein personalisiertes Transportmedium genutzt wurde | false |
| groupEmissionTransportMediumId | Long | Identifikationsnummer des verwendeten Transportmediums | 211 |
| groupId | Long | Identifikationsnummer der zugehörigen [Gruppe](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs) | 42 |
| groupEmission | Double | Ausgestoßene Menge CO2 in Kilogramm | 37 |
| groupEmissionScore | Double | Emissionswertung | 75.8 |
| groupEmissionCreateDate| Date| Zeitstempel der Speicherung | "2023-12-07T18:02:11.483+00:00" |

#### Beispiel Response Body
```json
[
   {
        "groupEmissionId": 1,
        "groupEmissionStartLocation": "Goslar",
        "groupEmissionEndLocation": "Berlin",
        "groupEmissionDistance":100000.0
        "groupEmissionCustomTransportMedium": false,
        "groupEmissionTransportMediumId": 13,
        "groupId": 1,
        "groupEmission": 37.789958586960005,
        "groupEmissionScore": 0.0,
        "groupEmissionCreateDate": "2024-04-19T12:56:32.024+00:00"
    }
]
```

---

# POST /api/groupEmission
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Folgende Wertepaare werden im Request Body benötigt (Siehe [GroupEmissionRequestDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#groupemissionrequestdto)):

| KEY              | Type   |Beschreibung                            | Beispiele             |
|:----------------:|:------:|----------------------------------------|-----------------------|
|startLocation     | String | Name des Startorts                     | "Magdeburg"           |
|endLocation       | String | Name des Zielorts                      | "Wernigerode"         |
| distance| Double | Länge der Route in Metern | 100000.0 |
|transportMediumDTO| [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | Das verwendete [Transportmedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) Request-Objekt | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#beispiel-request-objekt) |
|groupEmissionDTO       | [GroupEmissionDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#groupemissiondto) | Emissionswert aus der [Emission API](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)-Anfrage und Gruppen-Credentials  | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt#beispiel-objekt)         |

<br>

#### Beispiel Request Body:

> ℹ️ Für `startLocation`, `endLocation` und `transportMediumDTO` sollte die Anfrage, und für `groupEmission` die Antwort einer [Emission API](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)-Anfrage genutzt werden

```json
{
    "startLocation": "Goslar",
    "endLocation": "Berlin",
    "distance":100000.0,
    "transportMediumDTO": {
        "transportMediumName": "pkw",
        "transportMediumSize": "medium",
        "transportMediumFuel": "petrol" 
    },
    "groupEmissionDTO": {
        "groupEmission": 37.789958586960005,
        "groupEmissionNickName": "Test",
        "groupEmissionPassPhrase": "1234",
        "groupEmissionSize": 3
    }
}
```

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** das erzeugte [GroupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs#groupemissionresponsedto)-Objekt zurückgeben.

### Response Body

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupEmissionId| Integer | Identifikationsnummer der Gruppenemission | 100 |
| groupEmissionStartLocation | String | Startort der Route | "Wernigerode" |
| groupEmissionEndLocation | String | Zielort der Route | "Magdeburg" |
| groupEmissionDistance | Double | Länge der Route in Metern | 100000.0 |
| groupEmissionCustomTransportMedium | Boolean | Ob ein personalisiertes Transportmedium genutzt wurde | false |
| groupEmissionTransportMediumId | Long | Identifikationsnummer des verwendeten Transportmediums | 211 |
| groupId | Long | Identifikationsnummer der zugehörigen [Gruppe](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs) | 42 |
| groupEmission | Double | Ausgestoßene Menge CO2 in Kilogramm | 37 |
| groupEmissionScore | Double | Emissionswertung | 75.8 |
| groupEmissionCreateDate| Date| Zeitstempel der Speicherung | "2023-12-07T18:02:11.483+00:00" |

#### Beispiel Response Body
```json
{
    "groupEmissionId": 2,
    "groupEmissionStartLocation": "Goslar",
    "groupEmissionEndLocation": "Berlin",
    "groupEmissionDistance": 100000.0,
    "groupEmissionCustomTransportMedium": false,
    "groupEmissionTransportMediumId": 13,
    "groupId": 1,
    "groupEmission": 37.789958586960005,
    "groupEmissionScore": 0.0,
    "groupEmissionCreateDate": "2024-04-19T13:03:56.755+00:00"
}
```
