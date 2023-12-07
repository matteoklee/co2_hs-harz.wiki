# Was ist eine Gruppe?
Im Gegensatz zur klassischen Anmeldung mit Nutzerdaten, melden Reisende sich als Reise**gruppe** an, und legen eine Passphrase fest. Gruppen sind vollständig anonymisiert und geben keinen Rückschluss auf Individuen. Mit den gespeicherten Daten lassen sich jedoch anonymisierte Statistiken erstellen. <br> <br>
Gruppen werden automatisiert erstellt. `groupNickName`, `groupPassPhrase` und `groupSize` müssen identisch sein, um als gleiche Gruppe zu gelten, andernfalls wird eine neue Gruppe erstellt.
Der Gruppenname ist einzigartig.
<br> <br>
Eine Gruppe hat folgende Eigenschaften:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| groupId| Integer | Identifikationsnummer der Gruppe | 1 |
| groupNickName | String | Einzigartiger Name der Gruppe | "Die Harzer" |
| groupPassPhrase | String | Geheime Zeichenkette für Identitätsverifikation | "1234" |
| groupSize | Integer | Anzahl Reisende in der Gruppe | 4 |

#### Beispiel Objekt
```json
   "group": {
      "groupId": 1,
      "groupNickName": "Die Harzer",
      "groupPassPhrase": "1234",
      "groupSize": 4
   }
```