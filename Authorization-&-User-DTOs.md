# Was ist Authorization oder Nutzer?
Um einige Endpunkte vor unberechtigtem Zugriff zu schützen, wurde ein Nutzerlogin-System eingeführt, bei welchem ein potenzieller Nutzer sich mit seinem Konto (Nutzername, Passwort) anmelden muss.
Ein Konto hat dabei entweder die Rolle Admin, Autor, Entwickler oder Benutzer. Je nach Rolle stehen verschiedene Berechtigungen zur Verfügung.
Für die Verwendung geschützter Endpunkte ist ein gültiger JWT-Token nötig, welcher bei der Anmeldung erhalten wird.
Die Anmeldung erfolgt über den [Auth-Endpoint](https://github.com/matteoklee/co2_hs-harz/wiki/Authorization-Endpoint), siehe dort für eine detailliertere Beschreibung des Vorgangs.
<br> <br>

## Datenbank-Entität

Ein UserEntity hat folgende Eigenschaften:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| userId | Long | Identifikationsnummer des Nutzers | 1 |
| userName| String | Name des Benutzers | "Max Mustermann" |
| userPassword | String | (Verschlüsseltes) Passwort des Nutzers | "passwort" |
| userRole | UserRole| Rolle des Nutzers (_ADMIN, DEV, AUTHOR or USER_) | AUTHOR |

## UserDTO
Als Rückgabeobjekt bei API-Abfragen (bspw. [GET api/private/users](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#get-apiprivateusers)):

> Passwort wird (obwohl verschlüsselt) zur Sicherheit leer angezeigt

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| userId | Long | Identifikationsnummer des Nutzers | 1 |
| userName| String | Name des Benutzers | "Max Mustermann" |
| userPassword | String | Zensiertes Passwort des Nutzers | "" (blank)|
| userRole | UserRole | Rolle des Nutzers (_ADMIN, DEV, AUTHOR or USER_) | AUTHOR |

#### Beispiel Objekt
```json
"userDTO": {
   "userId": 1,
   "userNickName": "Max Mustermann",
   "userPassword": "",
   "userRole": "AUTHOR"
}
```

## Datenbank-Entität

Ein UserEntity hat folgende Eigenschaften:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| userId | Long | Identifikationsnummer des Nutzers | 1 |
| userName| String | Name des Benutzers | "Max Mustermann" |
| userPassword | String | (Verschlüsseltes) Passwort des Nutzers | "passwort" |
| userRole | UserRole| Rolle des Nutzers (_ADMIN, DEV, AUTHOR or USER_) | AUTHOR |

## UserDTO
Als Rückgabeobjekt bei API-Abfragen (bspw. [GET api/private/users](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#get-apiprivateusers)):

> Passwort wird (obwohl verschlüsselt) zur Sicherheit leer angezeigt

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| userId | Long | Identifikationsnummer des Nutzers | 1 |
| userName| String | Name des Benutzers | "Max Mustermann" |
| userPassword | String | Zensiertes Passwort des Nutzers | "" (blank)|
| userRole | UserRole | Rolle des Nutzers (_ADMIN, DEV, AUTHOR or USER_) | AUTHOR |

#### Beispiel Objekt
```json
"userDTO": {
   "userId": 1,
   "userNickName": "Max Mustermann",
   "userPassword": "",
   "userRole": "AUTHOR"
}
```

## JwtRequestDTO
Als Anfrageobjekt bei der Authorisierungsanfrage ([POST auth/login](https://github.com/matteoklee/co2_hs-harz/wiki/Authorization-Endpoint#post-authlogin)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| username| String | Name des Benutzers | "Max Mustermann" |
| password | String | Passwort des Nutzers | "passwort" |

#### Beispiel Objekt
```json
"jwtRequestDTO": {
   "username": "Max Mustermann",
   "password": "passwort"
}
```