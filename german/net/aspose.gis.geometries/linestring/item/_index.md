---
title: "LineString.Item"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "LineString-Eigenschaft. Gibt den IPoint am angegebenen Index zurück oder setzt ihn."
type: docs
weight: 80
url: /de/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Gibt den [`IPoint`](../../ipoint/) am angegebenen Index zurück oder setzt ihn.

```csharp
public IPoint this[int index] { get; set; }
```

| Parameter | Beschreibung |
| --- | --- |
| Index | Der Index. |

### Property Value

Der [`IPoint`](../../ipoint/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Index liegt außerhalb des gültigen Bereichs. |
| ArgumentNullException | Der Wert ist `null`. |
| ArgumentException | Punkt ist leer. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dieser Geometrie und [`SpatialReferenceSystem`](../spatialreferencesystem/) des Arguments sind beide nicht `null` und sind nicht gleich. |

### Siehe auch

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


