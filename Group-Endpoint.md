Coming soon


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