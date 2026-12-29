---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "GeographicDatum Konstruktor. Erstellt eine neue Instanz"
type: docs
weight: 10
url: /de/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Erstellt eine neue Instanz.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name dieses Datums. |
| ellipsoid | Ellipsoid | Ellipsoid dieses Datums. Darf nicht null sein. |
| toWgs84Parameters | BursaWolfParameters | Parameter, die der bursa wolf‑Formel übergeben werden können, um Koordinaten in diesem Datum in Koordinaten im WGS84‑Datum zu konvertieren. Wenn dieses Datum nahe an WGS84 liegt und keine Transformation erforderlich ist, übergeben Sie bursa wolf‑Parameter mit allen Werten auf 0 gesetzt. Ist null, wird ToWgs84 auf die Parameter [`IsNull`](../../bursawolfparameters/isnull/) gesetzt. |
| Bezeichner | Bezeichner | Bezeichner dieses Datums. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | ellipsoid ist null. |

### Siehe auch

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


