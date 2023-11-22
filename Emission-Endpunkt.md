Dieser API Endpunkt stellt Funktionen zur Berechnung der CO2-Emission zur Verfügung.

## Methoden
Folgende Funktionen können verwendet werden:
| Methode     | URL            | Beschreibung         | Beispiel Request Body | Beispiel Response  |
|:-----------:|----------------|----------------------|:---------------------:|:------------------:|
| POST        | api/emission      | Berechnet den CO2-Ausstoß für ein Fortbewegungsmittel zwischen Start- und Zielort | [JSON]() | [JSON]() |

## API Request
### Body
> ⚠️ Neben den vorgefertigten Verkehrsmitteln, kann in der Anfrage auch ein personalisiertes Verkehrsmittel angegeben werden. Siehe dafür [Personalisierte Beförderungsmittel]().

| KEY              | Type   | Default      |Beschreibung          | Beispiele             |
|:----------------:|:------:|--------------|----------------------|-----------------------|
|startLocation     | String | -            | Name des Startorts   | "Magdeburg"              |
|endLocation       | String | -            | Name des Zielorts    | "Wernigerode"         |
|transportMediumName       | String | -           | Eines der [vorgefertigen Verkehrsmittel]() oder personalisierter Name    | "pkw_otto_mittel"         |
|transportMediumConsumption       | Decimal | -           | Treibstoffverbrauch des Verkehrsmittels auf 100km    | 7.8         |
|custom       | Boolean | false            | Flag für personalisiertes Verkehrsmittel    | false         |
|transportMediumFuel       | String | -            | [Treibstoff]() für personalisiertes Transportmittel (optional)| "diesel"         |
---

#### Beispiel für ein vorgefertigtes Verkehrsmittel

```json
{
    "startLocation":"Magdeburg",
    "endLocation":"Wernigerode",
    "transportMediumName":"pkw_otto_mittel",
    "transportMediumConsumption":7.8
}
```

#### Beispiel für ein personalisiertes Verkehrsmittel

```json
{
    "startLocation":"Magdeburg",
    "endLocation":"Wernigerode",
    "transportMediumName":"f1_car",
    "transportMediumConsumption":48,
    "custom":true,
    "transportMediumFuel":"benzin"
}
```
---