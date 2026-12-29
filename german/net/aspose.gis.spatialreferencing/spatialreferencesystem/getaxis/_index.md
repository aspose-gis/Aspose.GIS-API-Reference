---
title: "SpatialReferenceSystem.GetAxis"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem-Methode. Gibt die Achse zurück, die die Dimension beschreibt"
type: docs
weight: 200
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/
---
## SpatialReferenceSystem.GetAxis method

Abrufen [`Axis`](../../axis/), die die Dimension beschreibt.

```csharp
public abstract Axis GetAxis(int dimension)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Dimension | Int32 | Anzahl der Dimension. |

### Rückgabewert

Achse, die die Dimension beschreibt.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | *dimension* ist kleiner als 0 oder größer bzw. gleich [`DimensionsCount`](../dimensionscount/) |

### Siehe auch

* class [Axis](../../axis/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


