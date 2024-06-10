# Was ist eine Emissionsberechnung?
Die Emissionsberechnung stellt die Kernfunktion des CO2-Rechners dar. Hierfür wird mithilfe von Start- und Endörtlichkeiten und eines [TransportMediums](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs) die Länge der Strecke, sowie die dabei freigesetzte äquivalente Menge CO2 berechnet.
<br> <br>

## Datenbank-Entität
Die Emissionsberechnung hängt mit keiner Datenbankentität zusammen. Berechnungen werden in [Gruppenemissionen](https://github.com/matteoklee/co2_hs-harz/wiki/Gruppenemission-DTOs) gespeichert.

## EmissionCalculationRequestDTO
Als Anfrageobjekt bei API-Abrufen (bspw. [POST api/emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| startLocation | String | Ursprung der Route | "Magdeburg" |
| endLocation | String | Destination der Route | "Wernigerode" |
| transportMediumDTO | [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | Das auf der Route verwendete Transportmedium | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-objekt) |

#### Beispiel Objekt
```json
"emissionCalculationRequestDTO": {
   "startLocation": "Magdeburg",
   "endLocation": "Wernigerode",
   "transportMediumDTO": {
      "transportMediumName": "CAR",
      "transportMediumSize": "LARGE",
      "transportMediumFuel": "PETROL",
      "transportMediumFuelConsumption": 9.2
   }
}
```

## EmissionCalculationResponseDTO
Als Rückgabeobjekt bei API-Abrufen (bspw. [POST api/emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| emission | Double | Auf der Route ausgestoßene CO2-Äquivalente | 37.78 |
| distance | Double | Länge der Route in Metern | 157670.7 |
| yearsToBind | Double | Wie viel Jahre ein Baum benötigt um die Emission zu kompensieren | 2.7 |
| neededTrees | Integer | Für die Kompensation in einem Jahr benötigte Bäume | 3 |

#### Beispiel Objekt
```json
"emissionCalculationResponseDTO": {
   "emission": 32.74,
   "distance": 54321.0
   "yearsToBind": {
      "years": 6,
      "months": 11,
      "days": 22
   },
   "neededTrees": 3
}
```

## EmissionCalculationKidsResponseDTO
Als Rückgabeobjekt bei API-Abrufen (bspw. [POST api/emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| transportMediumDTO | [TransportMediumDTO](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#transportmediumdto) | Zur Berechnung verwendetes Transportmedium | [JSON](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium-DTOs#beispiel-objekt) |
| emission | Double | Auf der Route ausgestoßene CO2-Äquivalente | 37.78 |
| distance | Double | Länge der Route in Metern | 157670.7 |
| yearsToBind | Double | Wie lange ein Baum benötigt um die Emission zu kompensieren, in Jahren, Monaten und Tagen | JSON |
| neededTrees | Integer | Für die Kompensation in einem Jahr benötigte Bäume | 3 |

#### Beispiel Objekt
```json
"emissionCalculationKidsResponseDTO": {
   "transportMediumDTO": {
      "transportMediumName": "CAR",
      "transportMediumSize": "LARGE",
      "transportMediumFuel": "PETROL",
      "transportMediumFuelConsumption": 9.2
   }
   "emission": 32.74,
   "distance": 54321.0
   "yearsToBind": {
      "years": 6,
      "months": 11,
      "days": 22
   },
   "neededTrees": 3
}
```

## YearsToBindResponseDTO
Als Rückgabeobjekt bei API-Abrufen (bspw. [POST api/emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)):

| KEY    | Type  | Beschreibung  | Beispiel  |
|--------|-------|---------------|-----------|
| years  | int | Ganze Jahre | 6 |
| month | int | Ganze Monate | 11 |
| days | int | Ganze Tage |22 |