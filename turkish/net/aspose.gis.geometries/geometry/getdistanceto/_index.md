---
title: "Geometry.GetDistanceTo"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometri ile belirtilen bir geometri arasındaki minimum mesafeyi hesaplar."
type: docs
weight: 240
url: /tr/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

Bu geometri ile belirtilen bir geometri arasındaki minimum mesafeyi hesaplar.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Mesafenin bulunacağı bir geometri. |

### Dönüş Değeri

Her iki geometri de [`IsEmpty`](../isempty/) değilse - geometrilerin en yakın noktaları arasındaki mesafe. En az bir geometri boşsa -1 döndürülür.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


