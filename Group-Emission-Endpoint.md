Dieser API Endpunkt stellt Funktionen zur Speicherung und Abfrage von [Gruppenemissionen](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt) zur Verfügung.
Für nähere Informationen zum Objekt `Group` oder `GroupEmission` siehe [Gruppen Objekt](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppen-Objekt), bzw. [Gruppenemission Objekt](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt)

> 🌐 http://217.160.66.229:8080/api/groupEmission

> ⚠️ Dieser Endpunkt ist zum aktuellen Zeitpunkt unvollständig und unterliegt Änderungen.

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | /api/groupEmission       | Gibt Liste aller gespeicherten [Gruppenemissionen](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt) (anonymisiert) zurück | - | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#beispiel-response-body)
| POST    | /api/groupEmission        | Speichert eine neue [Gruppenemission](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt) in der Datenbank | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#beispiel-request-body) | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#beispiel-response-body-1) 

---

# GET /api/groupEmission
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
> ⚠️ In späteren Versionen, wird hier ein Autorisierungsnachweis nötig sein.

### Body
Diese Methode erfordert keinen Request-Body

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen gespeicherten Gruppenemissionen zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON Array  | Liste aller gespeicherten Gruppenemissionen    | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#beispiel-response-body-1)  |

#### Beispiel Response Body
> ⚠️ Aktueller Stand! Dieses Response Entity wird noch überarbeitet und anonymisiert!
```json
[
   {
      "groupEmissionEntity": {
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
          },
          "groupEmission": 37.789958586960005,
          "groupEmissionScore": 0.0,
          "groupEmissionCreateDate": "2023-12-07T18:02:11.483+00:00"
      },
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
      },
      "groupEmissionScore": 0.0,
      "groupEmissionCreateDate": "2023-12-07T18:02:11.483+00:00",
      "groupEmission": 37.789958586960005
   }
]
```

---

# POST /api/groupEmission
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
> ⚠️ In späteren Versionen, wird hier ein Autorisierungsnachweis nötig sein.

### Body
Folgende Wertepaare werden im Request Body benötigt:

| KEY              | Type   | Default      |Beschreibung                            | Beispiele             |
|:----------------:|:------:|--------------|----------------------------------------|-----------------------|
|startLocation     | String | -            | Name des Startorts                     | "Magdeburg"           |
|endLocation       | String | -            | Name des Zielorts                      | "Wernigerode"         |
|transportMediumDTO| JSON   | -            | Das verwendete [Transportmedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) Request-Objekt | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#beispiel-request-objekt) |
|groupEmissionDTO       | JSON | -            | Emissionswert aus der [Emission API](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)-Anfrage mit `transportMediumDTO` und Gruppen-Credentials  | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt#beispiel-objekt)         |

<br>

#### Beispiel Request Body:

> ℹ️ Für `startLocation`, `endLocation` und `transportMediumDTO` sollte die Anfrage und für `groupEmission` die Antwort einer [Emission API](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)-Anfrage genutzt werden

```json
{
    "startLocation": "Goslar",
    "endLocation": "Berlin",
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** das erzeugte [GroupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt#als-response-objekt)-Objekt zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON | Erzeugtes [GroupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt#als-response-objekt)-Objekt    | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemissions-Objekt#beispiel-objekt-1)  |

#### Beispiel Response Body
> ⚠️ Aktueller Stand! Dieses Response Entity wird noch überarbeitet und anonymisiert!
```json
{
    "groupEmissionEntity": {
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
        },
        "groupEmission": 37.789958586960005,
        "groupEmissionScore": 0.0,
        "groupEmissionCreateDate": "2023-12-07T18:02:11.483+00:00"
    },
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
    },
    "groupEmissionScore": 0.0,
    "groupEmissionCreateDate": "2023-12-07T18:02:11.483+00:00",
    "groupEmission": 37.789958586960005
}
```
