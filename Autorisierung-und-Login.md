# API Sicherheit
Zum Schutz vor unautorisierter Nutzung, sind einige Endpunkte nicht öffentlich zugänglich.

Zur Nutzung dieser Endpunkte ist eine Autorisierung mittels eines Bearer-Tokens notwendig.

## Welche Endpunkte sind geschützt?

Alle Endpunkte, welche mit dem Pfad `/api/private/...` beginnen sind nicht ohne Autorisierung nutzbar.
Dies betrifft vor allem Endpunkte, welche zur Datenanalyse genutzt werden, oder welche Datensätze anpassen können.
Wird ein geschützter Endpunkt unautorisiert angefragt, wird der Statuscode `401 - Unauthorized` zurückgegeben.

## Wie Autorisiere ich mich?
Zur Autorisierung ist ein valides Nutzerkonto notwendig. Ein Nutzerkonto kann nur von Administratoren erstellt werden und verfügt über einen Nutzernamen, Passwort und eine Rolle. 
Mit den Anmeldedaten des Nutzerkontos, wird der [Login-Endpunkt]() aufgerufen, welcher bei erfolgreicher Verifizierung der Nutzerdaten einen JWT-Token zurückgibt. 

#### Beispiel Token:

`eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJhZG1pbiIsInJvbGVzIjoiQURNSU4iLCJpYXQiOjE3MTM1MzEyODksImV4cCI6MTcxMzUzODQ4OX0.ZITVhEseV9P8emDW9RnarKIAetglvLlUapyv5u2Szk-UtUpkR8uCLB75eshEmynjZbH_F6e_lrXh2JS4IsxkuA`

Dieser Token wird dem `Authorization`-Key im Anfrageheader zugewiesen.
Dabei ist zu beachten, dass der Token von dem Prefix `Bearer ` (mit Leerzeichen am Ende) angeführt werden muss.

#### Beispiel Bearer-Token:
![Bild zeigt einen Bearer-Token](https://i.imgur.com/cf90QSV.png)

Der Token hat eine Gültigkeit von 2 Stunden.

## Wie sicher sind diese Tokens?
JWT-Tokens enthalten den Nutzernamen des angemeldeten Kontos, sowie den Ablaufzeitpunkt des Tokens.
Jeder Token ist mithilfe eines Geheimschlüssels verschlüsselt, welcher beim Start des Backends zufällig generiert wird.