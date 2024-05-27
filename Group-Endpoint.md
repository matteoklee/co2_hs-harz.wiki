Dieser API Endpunkt stellt Funktionen zur Abfrage von [Gruppen](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs) zur Verfügung.

> 🌐 http://217.160.66.229:8080/api/private/group

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | /api/private/group | Gibt Liste aller gespeicherten Gruppen (zensiert) zurück | - | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Endpoint#beispiel-response-body)
| GET    | /api/private/users/csv | Exportiert eine CSV-Datei mit allen gespeicherten Gruppen (ohne Passphrase) | - | CSV-File

---

# GET /api/private/group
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen gespeicherten Gruppen (zensiert) zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | Array of [GroupResponseDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs#groupresponsedto)| Liste aller gespeicherten Gruppen | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs#beispiel-objekt)  |

#### Beispiel Response Body
```json
[
    {
      "groupId": 1,
      "groupNickName": "Die Harzer",
      "groupSize": 4,
      "groupCreateDate": "06.05.2024 13:37:00"
   },
   {
      "groupId": 2,
      "groupNickName": "Meine Gruppe",
      "groupSize": 2,
      "groupCreateDate": "01.07.2024 22:22:22"
   },
   ...
]
```

---

# GET /api/private/group/csv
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code 200 - OK eine CSV-Datei mit allen gespeicherten Gruppen (ohne Passphrase) zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code 401 - Unauthorized zurückgegeben.

### Response Body

Es wird eine CSV-Datei mit allen gespeicherten [Groups](https://github.com/matteoklee/co2_hs-harz/wiki/Group-DTOs#datenbank-entit%C3%A4t) zurückgegeben

---