---
title: "CircularString.Item"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "CircularString-Eigenschaft. Ruft das IPoint am angegebenen Index ab oder legt es fest"
type: docs
weight: 90
url: /de/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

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
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


