---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeographicDatum constructor. Maakt een nieuw exemplaar"
type: docs
weight: 10
url: /nl/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Maakt een nieuwe instantie.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van dit datum. |
| ellipsoid | Ellipsoid | Ellipsoid van dit datum. Kan niet null zijn. |
| toWgs84Parameters | BursaWolfParameters | Parameters die kunnen worden gegeven aan de bursa wolf-formule om coördinaten in dit datum te converteren naar coördinaten in WGS84 datum. Als dit datum dicht bij WGS84 ligt en er geen transformatie nodig is, geef bursa wolf-parameters door met alle waarden ingesteld op 0. Als null, zal ToWgs84 worden ingesteld op [`IsNull`](../../bursawolfparameters/isnull/) parameters. |
| identificatie | Identificatie | Identifier van dit datum. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | ellipsoid is null. |

### Zie ook

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


