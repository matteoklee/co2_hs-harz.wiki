Dieser API Endpunkt stellt Funktionen zur Berechnung der CO2-Emission zur Verfügung.
Nachfolgender Artikel erfordert Kenntnis über das [TransportMedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium)-Objekt.

🌐 http://217.160.66.229:8080/api/emission

# Methoden

| Method | URL                   | Beschreibung                   | Beispiel Request Body                   | Beispiel Response       |
|:------:|-----------------------|--------------------------------|-------------------------------------|-----------------------------|
| POST   | /api/emission         | Berechnet den CO<sub>2</sub> Ausstoß für ein Transportmedium zwischen Start- und Zielort | [JSON](#beispiel-request-body)    | 31.4159 |


# POST /api/emission
Berechnet die CO2-Emission für die Strecke zwischen zwei Orten für ein bestimmtes Transportmedium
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
|transportMediumDTO| JSON   | -            | Das zu verwendende [Transportmedium](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium) | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#beispiel-request-objekt) |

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
    }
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