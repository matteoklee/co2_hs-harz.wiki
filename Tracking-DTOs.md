# Was ist Tracking?
Um das Nutzerverhalten zu verstehen und zu analysieren, können anonymisierte Nutzungsdaten abgespeichert werden.
Die Speicherung ist dabei Backend-seitig möglichst frei und ohne großartig vorgeschriebene Datenobjekte.
Die Steuerung der Speicherung und des Abrufens, werden deshalb vollständig an das Frontend abgegeben.
Das Backend gibt lediglich die Beschränkung, dass die gespeicherten Daten einem von drei Datentypen zugeordnet werden kann:
- Wahrheitswerte (Boolean)
- Numerisch (Double, Long, Integer)
- Zeichenketten (Strings)
<br>
Die erhobenen Stats werden gebündelt in einem VisitorStats-Objekt abgespeichert.
<br> <br>

## Datenbank-Entitäten

Die **VisitorStatsEntity** hat folgende Eigenschaften:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| visitorStatsId | Long | Identifikationsnummer des VisitorStats | 1 |
| visitorStats | List of GenericStatEntities | Liste von erhobenen Stats | -- |
| visitorStatsCreationDate | Date | Zeitpunkt der Speicherung | -- |

Eine **GenericStatEntity** hat folgende Eigenschaften:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| statEntityId | Long | Identifikationsnummer des Stats | 1 |
| statEntityType | String | Typen-Bezeichner des Stats | "ButtonClick" |
| statEntityName | String | Name des Stats (spezialisiert) | "CalculateButton" |

Die Ausprägung **BooleanStatEntity** erweitert die generische Entität um:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| statEntityValue | Boolean | Gespeicherter Wahrheitswert | true |

Die Ausprägung **NumericStatEntity** erweitert die generische Entität um:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| statEntityValue | Double | Gespeicherter numerischer Wert | 42.0 |

Die Ausprägung **StringStatEntity** erweitert die generische Entität um:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| statEntityValue | String | Gespeicherte Zeichenkette | "MeinNutzerStat" |

## VisitorStatsRequestDTO
Übermittelt zu speichernde Stats.

Als Anfrageobjekt bei API-Aufrufen (bspw. [POST api/tracking](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| visitorStats | Array of [GenericStatDTOs](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#genericstatdto)| Array von GenericStatDTOs eines unbestimmten Typs | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#beispiel-objekt-2) |

#### Beispiel Objekt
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

## VisitorStatsResponseDTO
Übermittelt gespeicherte VisitorStats.

Als Rückgabeobjekt bei API-Aufrufen (bspw. [GET api/statistics/visits](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| id | Long | Identifikationsnummer des VisitorStats | 1 |
| timestamp | String | Zeitstempel des Speicherzeitpunkts | "2024-04-19T12:56:32.024+00:00" |
| visitorStats | Array of [GenericStatDTOs](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#genericstatdto)| Array von GenericStatDTOs eines unbestimmten Typs | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-DTOs#beispiel-objekt-2) |

#### Beispiel Objekt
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

## GenericStatDTO
Übermittelt Stats.

Als untergeordnetes Transferobjekt bei API-Aufrufen (bspw. [GET api/statistics/visits/stats](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| type | String | Typ-Bezeichner | "ButtonClick" |
| name | String | Spezialisierter Name | "CalculateButton" |
| value | T (_Boolean, Double, or String_)| Wert des Stats. Der Typ ist abhängig vom Stat | 42.0 |

#### Beispiel Objekt
```json
"genericStatDTO": {
   "type": "ButtonClick",
   "name": "CalculateButton",
   "value": 42.0
}
```