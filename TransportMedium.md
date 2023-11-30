# Was ist ein TransportMedium
Als **Transportmedium** bezeichnen wir das Verkehrsmittel, mit welchem gereist wird. <br> 
Als Request-Objekt besteht es aus folgenden drei Eigenschaften ([Genauere Angaben](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#erlaubte-angaben)):
1. [Name](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#name) _(1, 2, PKW, Bus, etc...)_
1. [Größe](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#größe) _(Klein, Mittel, Groß)_
1. [Treibstoff](https://github.com/matteoklee/co2_hs-harz/wiki/TransportMedium#treibstoff) _(Diesel, Benzin, etc...)_ <br>

Als Response-Objekt kommen die Eigenschaften... <br>
* ID
* Dateiname
* Verbrauch _(Treibstoffverbrauch)_

dazu. Siehe hierfür die Beispiele der [Transport API](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#beispiel-response-body)

Das Objekt `TransportMedium` ist für die Berechnung des CO2-Ausstoßes unerlässlich. Mithilfe dieses Objekts werden dem Backend alle erforderlichen Informationen geliefert, um aus dem Datensatz von Verkehrsmitteln das richtige auszuwählen.

#### Beispiel-Objekt
``` json
{
    "transportMediumName": "Pkw",
    "transportMediumSize": "gross",
    "transportMediumFuel": "diesel"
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
|  2   | Buslinie |
|  3   | Busreise |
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