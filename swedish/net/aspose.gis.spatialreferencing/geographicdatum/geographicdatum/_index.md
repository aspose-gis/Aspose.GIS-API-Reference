---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeographicDatum konstruktor. Skapar en ny instans"
type: docs
weight: 10
url: /sv/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Skapar ny instans.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namn på detta datum. |
| ellipsoid | Ellipsoid | Ellipsoid för detta datum. Får inte vara null. |
| toWgs84Parameters | BursaWolfParameters | Parametrar som kan ges till bursa wolf-formeln för att konvertera koordinater i detta datum till koordinater i WGS84 datum. Om detta datum är nära WGS84 och ingen transformation behövs, skicka bursa wolf-parametrar med alla värden satta till 0. Om null kommer ToWgs84 att sättas till [`IsNull`](../../bursawolfparameters/isnull/) parametrar. |
| identifierare | Identifierare | Identifierare för detta datum. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | ellipsoid är null. |

### Se även

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


