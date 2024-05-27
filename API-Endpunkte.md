## API Zugriff
Alle nachfolgenden Endpunkte sind aktuell unter dieser URL erreichbar: <br>
> 🌐 http://217.160.66.229:8080/api

## Endpunkte
| URL             | Beschreibung |
|:---------------:|--------------|
| /auth/[login](https://github.com/matteoklee/co2_hs-harz/wiki/Authorization-Endpoint#post-authlogin) | Nutzeranmeldung
| /api/[emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint)   | Berechnung der CO2 Emission
| /api/[group](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Endpoint)| Abfrage und Verwaltung von Gruppen
| /api/[groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint)| Speichern und Abfragen von Gruppenemissionen
| /api/[statistics](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint) | Abrufen von Statistiken |
| /api/[tracking](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint) | Speichern von Nutzerverhalten |
| /api/[transport](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint)  | Abfrage von Transportmitteln, Treibstoff, etc.

## API Tree
[/auth](https://github.com/matteoklee/co2_hs-harz/wiki/Authorization-Endpoint) <br>
`└──`[/login](https://github.com/matteoklee/co2_hs-harz/wiki/Authorization-Endpoint#post-authlogin) <br>
`     └──`[[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Authorization-Endpoint#post-authlogin)<br>

[/api](https://github.com/matteoklee/co2_hs-harz/wiki/API-Endpunkte) <br>
`├──`[/private](https://github.com/matteoklee/co2_hs-harz/wiki/Autorisierung-und-Login#api-sicherheit) <br>
`│    ├──`[/group](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Endpoint) <br>
`│    │    ├──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Endpoint#get-apiprivategroup) <br>
`│    │    └──`[/csv](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Endpoint#get-apiprivategroupcsv) <br>
`│    │         └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Endpoint#get-apiprivategroupcsv) <br>
`│    ├──`[/groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint) <br>
`│    │    ├──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#get-apiprivategroupemission) <br>
`│    │    └──`[/csv](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#get-apiprivategroupemissioncsv) <br>
`│    │         └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#get-apiprivategroupemissioncsv) <br>
`│    ├──`[/transport](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint) <br>
`│    │    └──`[/csv](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apiprivatetransportcsv) <br>
`│    │         └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Transport-Endpoint#get-apiprivatetransportcsv) <br>
`│    ├──`[/tracking](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint) <br>
`│    │    ├──`[/csv](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingcsv) <br>
`│    │    │    └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingcsv) <br>
`│    │    └──`[/stats](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingstatsnumericcsv) <br>
`│    │         ├──`[/numeric](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingstatsnumericcsv) <br>
`│    │         │    └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingstatsnumericcsv) <br>
`│    │         ├──`[/boolean](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingstatsbooleancsv) <br>
`│    │         │    └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingstatsbooleancsv) <br>
`│    │         └──`[/string](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingstatsstringcsv) <br>
`│    │              └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#get-apiprivatetrackingstatsstringcsv) <br>
`│    ├──`[/register](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#post-apiprivateregister) <br>
`│    │    └──`[[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#post-apiprivateregister) <br>
`│    └──`[/users](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#get-apiprivateusers) <br>
`│         ├──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#get-apiprivateusers) <br>
`│         └──`[/csv](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#get-apiprivateuserscsv) <br>
`│              └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/User-Endpoint#get-apiprivateuserscsv) <br>
`├──`[/emission](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint) <br>
`│    ├──`[[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint#post-apiemission) <br>
`│    └──`[/kids](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint#post-apiemissionkids) <br>
`│         └──`[[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Emission-Endpoint#post-apiemissionkids) <br>
`├──`[/groupEmission](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint) <br>
`│    └──`[[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Group-Emission-Endpoint#post-apigroupemission) <br>
`├──`[/statistics](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint) <br>
`│    ├──`[/emissions](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsemissions) <br>
`│    │    ├──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsemissions) <br>
`│    │    ├──`[/aggregation](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsaggregation) <br>
`│    │    │    └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsaggregation) <br>
`│    │    ├──`[/transport](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsemissionstransport) <br>
`│    │    │    └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsemissionstransport) <br>
`│    │    └──`[/distance](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsemissionsdistance) <br>
`│    │         └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsemissionsdistance) <br>
`│    └──`[/visits](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsvisits) <br>
`│         ├──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsvisits) <br>
`│         └──`[/stats](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsvisitsstats) <br>
`│              └──`[[GET]](https://github.com/matteoklee/co2_hs-harz/wiki/Statistics-Endpoint#get-apiprivatestatisticsvisitsstats) <br>
`├──`[/tracking](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint) <br>
`│    └──`[[POST]](https://github.com/matteoklee/co2_hs-harz/wiki/Tracking-Endpoint#post-apitracking) <br>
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
