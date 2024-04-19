Dieser API Endpunkt stellt Funktionen zur Registrierung und Abfrage von Nutzerkonten zur Verfügung.

> 🌐 http://217.160.66.229:8080/api/private/users

> 🌐 http://217.160.66.229:8080/api/private/register

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| GET    | /api/private/users | Gibt Liste aller gespeicherten Nutzerkonten (zensiert) zurück | - | [JSON]()
| POST   | /api/private/register | Registriert ein neues Nutzerkonto | [JSON]() | [JSON]() 

---

# GET /api/private/users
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
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** eine Liste mit allen gespeicherten Nutzerkonten (zensiert) zurückgeben. Bei einem fehlenden, oder ungültigen Bearer-Token, wird der Response Code **401 - Unauthorized** zurückgegeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON Array  | Liste aller gespeicherten Nutzerkonten | [JSON]()  |

#### Beispiel Response Body
```json
[
    {
        "userId": 1,
        "username": "Max Mustermann",
        "password": "",
        "role": "USER"
    }
]
```

---

# POST /api/private/register
## API Request
Dieses Kapitel beschreibt, welche Angaben zur korrekten Ausführung der Anfrage benötigt werden.

### Header
Zur Autorisation wird ein gültiger JWT-Bearer-Token benötigt.
Folgende Header Values werden erwartet:

| Key | Value | Beispiel |
|:---:|-------|----------|
| Authorization | Bearer ... | "Bearer eyJh...xkuA" |

### Body
Folgende Wertepaare werden im Request Body benötigt:

| KEY              | Type   | Default      |Beschreibung                            | Beispiele             |
|:----------------:|:------:|--------------|----------------------------------------|-----------------------|
| username | String | -            | Nutzername                     | "Max Mustermann"           |
| password | String | -            | Passwort des Nutzers           | "passwort"         |
| role | String | -            | Die Rolle des Nutzers | USER |

<br>

#### Beispiel Request Body:

> ℹ️ Für `password` sollte in jedem Fall ein **sicheres, zufallsgeneriertes** Passwort verwendet werden! Nutze ggf. einen [Online-Passwort-Generator](https://1password.com/password-generator/). Passwörter sollten entweder mit Stift und Papier, oder in einem [Passwortmanager](https://keepass.info/) gespeichert werden. Ein System zum zurücksetzen von Passwörtern ist **nicht** vorgesehen und muss individuell von einem Admin durchgeführt werden!

```json
{
    "username":"Max Mustermann",
    "password":"passwort",
    "role":"USER"
}
```

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** das erzeugte Nutzerkonto (zensiert) zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| -   | JSON | Erzeugtes Nutzerkonto (zensiert) | [JSON]()  |

#### Beispiel Response Body
```json
{
    "userId": 1,
    "username": "Max Mustermann",
    "password": "",
    "role": "USER"
}
```
