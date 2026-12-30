---
title: "GeometryCollection.Add"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeometryCollection yöntemi. Belirtilen geometriyi koleksiyona ekler"
type: docs
weight: 110
url: /tr/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Belirtilen geometriyi koleksiyona ekler.

```csharp
public void Add(IGeometry geometry)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| geometri | IGeometry | Eklenecek geometri. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Koleksiyon bu türdeki geometrileri kabul etmiyor. |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)` bu geometri için ve argümanın `[`SpatialReferenceSystem`](../spatialreferencesystem/)` ikisi de `null` değil ve birbirine eşit değil. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


