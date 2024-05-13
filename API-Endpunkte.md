## API Zugriff
Alle nachfolgenden Endpunkte sind aktuell unter dieser URL erreichbar: <br>
> 🌐 http://217.160.66.229:8080/api

## Endpunkte
| URL             | Beschreibung |
|:---------------:|--------------|
| /api/[emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)   | Berechnung der CO2 Emission
| /api/[group](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Endpoint)| Abfrage und Verwaltung von Gruppen
| /api/[groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint)| Speichern und Abfragen von Gruppenemissionen
| /api/[statistics](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint) | Abrufen von Statistiken |
| /api/[tracking](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint) | Speichern von Nutzerverhalten |
| /api/[transport](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint)  | Abfrage von Transportmitteln, Treibstoff, etc.

## API Tree
[/auth]() <br>
`└──`[/login]() <br>
`     └──`[[POST]]()<br>

[/api](https://github.com/matteoklee/co2_hs-harz/wiki/API-Endpunkte) <br>
`├──`[/private]() <br>
`│    ├──`[/group]() <br>
`│    │    └──`[[GET]]() <br>
`│    ├──`[/groupEmission]() <br>
`│    │    └──`[[GET]]() <br>
`│    ├──`[/register]() <br>
`│    │    └──`[[POST]]() <br>
`│    └──`[/users]() <br>
`│         └──`[[GET]]() <br>
`├──`[/emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint) <br>
`│    ├──`[[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint#post-apiemission) <br>
`│    └──`[/kids]() <br>
`│         └──`[[POST]]() <br>
`├──`[/groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint) <br>
`│    └──`[[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#post-apigroupemission) <br>
`├──`[/statistics](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint) <br>
`│    ├──`[/emissions]() <br>
`│    │    ├──`[[GET]]() <br>
`│    │    ├──`[/aggregation]() <br>
`│    │    │    └──`[[GET]]() <br>
`│    │    ├──`[/transport]() <br>
`│    │    │    └──`[[GET]]() <br>
`│    │    └──`[/distance]() <br>
`│    │         └──`[[GET]]() <br>
`│    └──`[/visits]() <br>
`│         ├──`[[GET]]() <br>
`│         └──`[/stats]() <br>
`│              └──`[[GET]]() <br>
`├──`[/tracking](https://github.com/matteoklee/co2_hs-harz/wiki/Attraction-Endpoint) <br>
`│    └──`[[POST]]() <br>
`└──`[/transport](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint) <br>
`     ├──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransport) <br>
`     ├──`[/size](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportsize) <br>
`     │    ├──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportsize) <br>
`     │    └──`[/{id}](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportsizeid) <br>
`     │         └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportsizeid) <br>
`     └──`[/fuel](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportfuel) <br>
`          ├──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportfuel) <br>
`          └──`[/{id}](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportfuelid) <br>
`               └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apitransportfuelid) <br>
