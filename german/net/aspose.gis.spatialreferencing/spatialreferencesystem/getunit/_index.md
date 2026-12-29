---
title: "SpatialReferenceSystem.GetUnit"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem-Methode. Ermittelt die Einheit der Dimension"
type: docs
weight: 210
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/getunit/
---
## SpatialReferenceSystem.GetUnit method

Erhalte [`Unit`](../../unit/) der Dimension.

```csharp
public abstract Unit GetUnit(int dimension)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Dimension | Int32 | Anzahl der Dimension. |

### Rückgabewert

Einheit der Dimension.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | *dimension* ist kleiner als 0 oder größer bzw. gleich [`DimensionsCount`](../dimensionscount/) |

### Siehe auch

* class [Unit](../../unit/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


