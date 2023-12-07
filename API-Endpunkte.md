## API Zugriff
Alle nachfolgenden Endpunkte sind aktuell unter dieser URL erreichbar: <br>
> 🌐 http://217.160.66.229:8080/api

## Endpunkte
| URL             | Beschreibung |
|:---------------:|--------------|
| /api/[emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)   | Berechnung der CO2 Emission
| /api/[transport](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint)  | Abfrage von Transportmitteln, Treibstoff, etc.
| /api/[attractions](https://github.com/matteoklee/co2_hs-harz/wiki/Attraction-Endpunkt)| Abfrage und Verwaltung von Attraktionen
| /api/[group](https://as2.ftcdn.net/v2/jpg/00/89/02/67/1000_F_89026793_eyw5a7WCQE0y1RHsizu41uhj7YStgvAA.jpg)| Abfrage und Verwaltung von Gruppen
| /api/[groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint)| Speichern und Abfragen von Gruppenemissionen

## Auf einen Blick
[/api](https://github.com/matteoklee/co2_hs-harz/wiki/API-Endpunkte) <br>
* [/emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint) <br>
   * [[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint#post-apiemission) <br>
* [/transport](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint) <br>
   * [[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransport) <br>
   * [/size](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportsize) <br>
      * [[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportsize) <br>
      * [/{id}](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportsizeid) <br>
         * [[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportsizeid) <br>
   * [/fuel](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportfuel) <br>
      * [[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportfuel) <br>
      * [/{id}](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportfuelid) <br>
         * [[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportfuelid) <br>
* [/group](https://as2.ftcdn.net/v2/jpg/00/89/02/67/1000_F_89026793_eyw5a7WCQE0y1RHsizu41uhj7YStgvAA.jpg) <br>
* [/groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint) <br>
     * [[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#get-apigroupemission) <br>
     * [[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#post-apigroupemission) <br>
* [/attraction](https://github.com/matteoklee/co2_hs-harz/wiki/Attraction-Endpoint) <br>
     * [[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Attraction-Endpoint#find-all-existing-attractions---get-apiattractions) <br>
     * [/{id}](https://github.com/matteoklee/co2_hs-harz/wiki/Attraction-Endpoint#find-an-attraction-by-id---get-apiattractionsid)<br>
        * [[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Attraction-Endpoint#find-an-attraction-by-id---get-apiattractionsid) <br>
     * [[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Attraction-Endpoint#create-an-attraction---post-apiattractions) <br>
     * [[PUT]](https://github.com/matteoklee/co2_hs-harz/wiki/Attraction-Endpoint#update-an-attraction---put-apiattractions) <br>
