Dieser API Endpunkt stellt Funktionen zur Berechnung der CO2-Emission zur Verfügung.

🌐 http://217.160.66.229:8080/api/emission

## Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| POST   | /api/emission         | Berechnet den CO<sub>2</sub> Ausstoß für ein Transportmedium zwischen Start- und Zielort | [JSON](#beispiel-request-body)        | [JSON](#api-response)                      |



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
|transportMediumDTO| JSON   | -            | Das zu verwendende [Transportmedium](#transportmedium-transferobjekt-dto) | [JSON](#beispiel) |

<br>

#### Beispiel Request Body:

> ℹ️ Für `transportMediumSize` und `transportMediumFuel` kann sowohl die ID, als auch der Bezeichner verwendet werden

```json
{
    "startLocation":"Magdeburg",
    "endLocation":"Wernigerode",
    "transportMediumDTO":{
        "transportMediumName":"Pkw", 
        "transportMediumSize":"gross",  
        "transportMediumFuel":2 
    },
}
```

<br>

---

<br>

## API Response
Die API wird, sofern kein Fehler aufgetreten ist, mit dem Response Code **200 - OK** die CO2-Emission in Kilogramm zurückgeben.

### Response Body

| KEY              | Type    |Beschreibung           | Beispiele                |
|:----------------:|:-------:|-----------------------|--------------------------|
| co2              | double  | Ausgestoßene CO2 Equivalente in kg    | 31.4159  |

<br>

---

<br>

## Transportmedium Transferobjekt (DTO)
Das `transportMediumDTO` wird zur Übertragung von Informationen über das Transportmedium genutzt. 
Aus den hier angegebenen Werten wird im Backend die passende Datenbasis ausgewählt und der CO2-Ausstoß berechnet.
Folgende Wertepaare werden im `transportMediumDTO` benötigt:

> ℹ️ Für `transportMediumSize` und `transportMediumFuel` kann sowohl die ID, als auch der Bezeichner verwendet werden

| KEY               | Type              | Default      |Beschreibung                            | Beispiele             |
|:-----------------:|:-----------------:|--------------|----------------------------------------|-----------------------|
|transportMediumName| String            | -            | Name des Transportmediums              | "Pkw"                 |
|transportMediumSize| String / Integer  | 0            | Größenvariante des Transportmediums    | "klein"               |
|transportMediumFuel| String / Integer  | 0            | Treibstoff des Verkehrsmittels         | 5                     |

<br>

#### Beispiel:
```json
{
    "transportMediumName":"pkw",
    "transportMediumSize":3,
    "transportMediumFuel":"diesel"
}
```

---

### Transportmedium Namen
Diese Tabelle zeigt, welche Werte als `transportMediumName` angegeben werden dürfen.

> ℹ️ Dies ist nur eine Momentaufnahme, aktuell verfügbare Namen können mit dem [Transport Endpunkt]() abgefragt werden.

| ID                | Beschreibung                                  |
|:-----------------:|-----------------------------------------------|
| Fahrrad           | Alle Arten von Fahrrädern                     |
| Pkw               | Alle Arten von persönlichen Kraftfahrzeugen   |
| Bus_linie         | Bus im Linienbetrieb (bspw. Stadtbus)         |
| Bus_reise         | Reisebus                                      |
| Zug               | Zug                                           |

### Transportmedium Größen
Diese Tabelle zeigt, welche Werte als `transportMediumSize` angegeben werden dürfen.

> ℹ️ Dies ist nur eine Momentaufnahme, aktuell verfügbare Namen können mit dem [Transport Endpunkt]() abgefragt werden.

| ID | Bezeichnung  |Beschreibung                                   |
|:--:|:------------:|-----------------------------------------------|
| 0  | default      | -                                             |
| 1  | klein        | Kleine Fahrzeugvariante.                      |
| 2  | mittel       | Mittlere Fahrzeugvariante                     |
| 3  | gross        | Große Fahrzeugvariante                        |

### Transportmedium Treibstoff
Diese Tabelle zeigt, welche Werte als `transportMediumFuel` angegeben werden dürfen.

> ℹ️ Dies ist nur eine Momentaufnahme, aktuell verfügbare Namen können mit dem [Transport Endpunkt]() abgefragt werden.

| ID | Bezeichnung  |Beschreibung                                   |
|:--:|:------------:|-----------------------------------------------|
| 0  | default      | -                                             |
| 1  | Otto         | Benzin                                        |
| 2  | Diesel       | Diesel                                        |
| 3  | PHEV_Diesel  | Diesel Plug-In-Hybrid (50% Elektrisch)        |
| 4  | PHEV_Otto    | Benzin Plug-In-Hybrid (50% Elektrisch)        |
| 5  | Elektro      | Vollelektrisch                                |
| 6  | CNG          | Erdgas                                        |
| 7  | LPG          | Autogas                                       |
