# Was ist ein Transportmedium?
Als **Transportmedium** wird das zur Reise genutzte Verkehrsmittel bezeichnet. <br> 
Transportmedien werden bei Start der Applikation aus einem Datensatz ausgelesen und automatisch generiert. <br>
Ein TransportMedium besitzt drei Kernkomponenten, welche sie voneinander abheben:
1. [Name](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#name) _(1, 2, PKW, Bus, etc...)_
1. [Größe](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#größe) _(Klein, Mittel, Groß)_
1. [Treibstoff](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#treibstoff) _(Diesel, Benzin, etc...)_ <br>

## Datenbank-Entität

Ein TransportMedium in hat folgende Eigenschaften:
| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| transportMediumId | Long | Identifikationsnummer | 1 |
| transportMediumFileName | String | Dateiname der Quelldaten | "Pkw_Otto_gross_DE_2020_Basis.htm.htm" |
| transportMediumName | [TransportMediumName](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#name) | Name / Typ des TransportMediums | CAR |
| transportMediumSize | [TransportMediumSize](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#größe) | Größe des TransportMediums | LARGE |
| transportMediumFuel | [TransportMediumFuel](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#treibstoff) | Treibstoff des TransportMediums | PETROl |
| transportMediumConsumption | Double | Treibstoffverbrauch auf 100km | 5.2 |
| transportMediumVersion | Double | Versionsnummer | 1.0 |## 

## TransportMediumDTO
Als Übergabeobjekt bei API-Anfragen (bspw. [POST /api/transport](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| transportMediumName | String (aus [Liste](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#key--transportmediumname)) | Name bzw. Typ des Transportmediums | "CAR" |
| transportMediumSize | String (aus [Liste](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#key--transportmediumsize)) | Größe des Transportmediums | "LARGE" |
| transportMediumFuel | String (aus [Liste](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#key--transportmediumfuel)) | Treibstoff des Transportmediums | "PETROL" |
| transportMediumFuelConsumption | Double | Personalisierter Treibstoffverbrauch | 5.2 |

#### Beispiel Objekt
```json
"transportMediumDTO": {
   "transportMediumName": "CAR",
   "transportMediumSize": "LARGE",
   "transportMediumFuel": "PETROL",
   "transportMediumFuelConsumption": 5.2
}
```

## TransportMediumResponseDTO
Als Rückgabeobjekt bei API-Anfragen (bspw. [/api/transport](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransport)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| transportMediumConsumption | Double | Treibstoffverbrauch pro Kilometer | 0.069517 |
| transportMediumFileName | String | Name der Quell-Datei | "Pkw_PHEV_Otto_gross_DE_2020_50.htm.htm" |
| transportMediumName | String (aus [Liste](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#key--transportmediumname)) | Name bzw. Typ des Transportmediums | "CAR" |
| transportMediumSize | String (aus [Liste](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#key--transportmediumsize)) | Größe des Transportmediums | "LARGE" |
| transportMediumFuel | String (aus [Liste](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#key--transportmediumfuel)) | Treibstoff des Transportmediums | "PETROL" |
| transportMediumId | Long | Identifikationsnummer des Transportmediums | 152 |

#### Beispiel Objekt
``` json
"transportMediumResponseDTO": {
   "transportMediumConsumption":0.069517,
   "transportMediumFileName":"Pkw_PHEV_Otto_gross_DE_2020_50.htm.htm",
   "transportMediumName":"Pkw",
   "transportMediumFuel":"PHEV_OTTO",
   "transportMediumSize":"LARGE",
   "transportMediumId":152
}
```

# Erlaubte Angaben
Damit im Backend ein Transportmedium gefunden werden kann, müssen für die Eigenschafften erlaubte Werte verwendet werden, welche in den folgenden Abschnitten nachgelesen, oder dynamisch mithilfe der [Transport API](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint) abgerufen werden können

## Name
Eher als Verkehrsmittel-Typ zu verstehen, muss für `transportMediumName` entweder die **ID** oder einer der **erlauben Bezeichner** des Verkehrsmittels angegeben werden:
> ℹ️ Groß- bzw. Kleinschreibung wird nicht berücksichtigt

#### Key = `transportMediumName`

|  ID  |  Erlaubte Bezeichner |
|:----:|------------------|
|  0   | Default |
|  1   | Pkw, Car |
|  2   | Buslinie, bus_public |
|  3   | Busreise, bus_tour |
|  4   | Zug, Train |
|  5   | Fahrrad, Bike |
|  6   | Fussgaenger, Fuß, Foot |

## Größe
Für `transportMediumSize` muss entweder die **ID** oder einer der **erlauben Bezeichner** der Größe angegeben werden:
> ℹ️ Groß- bzw. Kleinschreibung wird nicht berücksichtigt

#### Key = `transportMediumSize`

|  ID  |  Erlaubte Bezeichner |
|:----:|------------------|
|  0   | Default |
|  1   | klein, small |
|  2   | mittel, medium|
|  3   | gross, large |

## Treibstoff
Für `transportMediumFuel` muss entweder die **ID** oder einer der **erlauben Bezeichner** des Treibstoffs angegeben werden:
> ℹ️ Groß- bzw. Kleinschreibung wird nicht berücksichtigt

#### Key = `transportMediumFuel`

|  ID  |  Erlaubte Bezeichner |
|:----:|------------------|
|  0   | Default |
|  1   | Otto, Petrol, Benzin |
|  2   | Diesel |
|  3   | PHEV_Diesel |
|  4   | PHEV_Otto |
|  5   | Elektro, Electric |
|  6   | Erdgas, CNG |
|  7   | Autogas, LPG |

# Valide Kombinationen
Der aktuell verwendete Datensatz erlaubt nur insgesamt 23 verschiedene Transportmedien (von theoretisch 126). Diese Differenz existiert, da die meisten Größenvarianten und Treibstoffvarianten nur auf den PKW anwendbar sind. <br>
Hier ist eine Liste der aktuell verfügbaren Größen- und Treibstoffvarianten zu den jeweiligen Verkehrsmittelnamen:

> ℹ️ ✔️ bedeutet, diese Kombination existiert mit der Größenvariante Default (0).

|  Name / Fuel ->       | Default (0) | Benzin (1) | Diesel (2) | PHEV_Diesel (3) | PHEV_Otto (4) | Elektro (5) | Erdgas (6) | Autogas (7) |
|:---------------------:|:-----------:|:----------:|:----------:|:---------------:|:-------------:|:-----------:|:----------:|:-----------:|
| Default (0)           | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Pkw (1)               | ❌ | klein, mittel, groß | klein, mittel, groß | klein, mittel, groß | klein, mittel, groß | klein, mittel | ❌ | mittel |
| Buslinie (2)          | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ | ✔️ | ❌ | ❌ |
| Busreise (3)          | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Zug (4)               | ❌ | ❌ | ✔️ | ❌ | ❌ | ✔️ | ❌ | ❌ | ❌ |
| Fahrrad (5)           | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✔️ |
| Fussgaenger (6)       | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✔️ |
