Dieser API Endpunkt stellt Funktionen zur Authentifikation von Nutzern zur Verfügung.
Die Authentifikation ist ein notwendiger Schritt für die Nutzung von privaten Endpunkten

> 🌐 http://217.160.66.229:8080/auth/login

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| POST    | /auth/login | Verifiziert Anmeldedaten und gibt bei Erfolg einen Bearer-Token zurück | [JSON]() | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Authorization-Endpoint#beispiel-response-body)

---

# POST /auth/login
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Diese Methode erwartet keine besonderen Header.

### Body
Folgende Wertepaare werden im Request Body benötigt:

| KEY              | Type   | Default      |Beschreibung                            | Beispiele             |
|:----------------:|:------:|--------------|----------------------------------------|-----------------------|
| username | String | -            | Nutzername                     | "Max Musermann"           |
| password | String | -            | Passwort des Nutzers                      | "zyIK9e-"         |

<br>

#### Beispiel Request Body:

```json
{
    "username": "Max Musermann",
    "password": "zyIK9e-",
}
```

## API Response
Die API wird, sofern kein Fehler aufgetreten ist und die Nutzerdaten valide sind, mit dem Response Code **200 - OK** den erzeugten Bearer-Token zurückgeben.
Sollten Nutzername und Passwort keinem Nutzerkonto zugeordnet werden können, wird `401 - Unauthorized` zurückgegeben und der fehlgeschlagene Anmeldeversuch dokumentiert.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| token   | String | Erzeugten Bearer-Token | `eyJhbGciOiJIUzUxMiJ9.eyJzdW...xkuA`  |

#### Beispiel Response Body
```
{
   "token":"eyJhbGciOiJIUzUxMiJ9.eyJzdW...xkuA"
}
```
