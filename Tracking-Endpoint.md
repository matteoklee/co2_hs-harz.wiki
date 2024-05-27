Dieser API Endpunkt stellt Funktionen zur Abfrage und Speicherung von Nutzerverhaltensdaten zur Verfügung.

> 🌐 http://217.160.66.229:8080/api/tracking

> 🌐 http://217.160.66.229:8080/api/private/tracking

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | /api/private/tracking/csv | Exportiert alle VisitorStats als CSV-Datei | - | CSV-File
| GET    | /api/private/tracking/stats/numeric/csv | Exportiert alle numerischen Stats als CSV-Datei | - | CSV-File
| GET    | /api/private/tracking/stats/boolean/csv | Exportiert alle boolschen Stats als CSV-Datei | - | CSV-File
| GET    | /api/private/tracking/stats/string/csv | Exportiert alle String-Stats als CSV-Datei | - | CSV-File
| POST   | /api/tracking | Speichert Verhaltensdaten im Backend | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#beispiel-objekt) | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#beispiel-objekt-1) 

---

# GET /api/private/tracking/csv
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine CSV-Datei mit allen gespeicherten VisitorStats zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.

### Response Body
Es wird eine CSV-Datei mit allen gespeicherten [VisitorStatEntities](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#datenbank-entit%C3%A4ten) zurückgegeben

---

# GET /api/private/tracking/stats/numeric/csv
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine CSV-Datei mit allen gespeicherten numerischen Stats zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.

### Response Body
Es wird eine CSV-Datei mit allen gespeicherten [NumericStatEntities](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#datenbank-entit%C3%A4ten) zurückgegeben

---

# GET /api/private/tracking/stats/boolean/csv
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine CSV-Datei mit allen gespeicherten boolschen Stats zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.

### Response Body
Es wird eine CSV-Datei mit allen gespeicherten [BooleanStatEntities](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#datenbank-entit%C3%A4ten) zurückgegeben

---

# GET /api/private/tracking/stats/string/csv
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine CSV-Datei mit allen gespeicherten String-Stats zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.

### Response Body
Es wird eine CSV-Datei mit allen gespeicherten [StringStatEntities](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#datenbank-entit%C3%A4ten) zurückgegeben

---

# POST /api/tracking
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Folgende Wertepaare werden im Request Body benötigt (siehe [VisitorStatsRequestDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#visitorstatsrequestdto)):

| KEY              | Type   |Beschreibung                            | Beispiele             |
|:----------------:|:------:|----------------------------------------|-----------------------|
| visitorStats | Array of [GenericStatDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#genericstatdto) | Liste von generischen Stats. Diese können die Ausprägung String-, Boolean- oder NumericStat haben | {[[JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#beispiel-objekt-2)]}           |

<br>

#### Beispiel Request Body:

```json
"visitorStatsRequestDTO": {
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
}
```

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** das erzeugte VisitorStats-Objekt zurückgeben.

### Response Body
Siehe [VisitorStatsResponseDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#visitorstatsresponsedto).

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| id | Long | Identifikationsnummer des VisitorStats | 1 |
| timestamp | String | Zeitstempel des Speicherzeitpunkts | "2024-04-19T12:56:32.024+00:00" |
| visitorStats | Array of [GenericStatDTO](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#genericstatdto) | Liste von generischen Stats. Diese können die Ausprägung String-, Boolean- oder NumericStat haben | {[[JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#beispiel-objekt-2)]}           |

#### Beispiel Response Body
```json
"visitorStatsResponseDTO": {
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
}
```
