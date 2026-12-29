---
title: "Polygon.AddInteriorRing"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Polygon-Methode. Fügt einen Innenring hinzu."
type: docs
weight: 90
url: /de/net/aspose.gis.geometries/polygon/addinteriorring/
---
## Polygon.AddInteriorRing method

Fügt einen inneren Ring hinzu.

```csharp
public void AddInteriorRing(ILinearRing ring)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ring | ILinearRing | Der hinzuzufügende Ring. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Das Argument ist `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dieser Geometrie und [`SpatialReferenceSystem`](../spatialreferencesystem/) des Arguments sind beide nicht `null` und sind nicht gleich. |

### Siehe auch

* interface [ILinearRing](../../ilinearring/)
* class [Polygon](../)
* namespace [Aspose.Gis.Geometries](../../polygon/)
* assembly [Aspose.GIS](../../../)


