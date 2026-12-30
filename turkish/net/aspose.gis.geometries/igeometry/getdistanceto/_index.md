---
title: "IGeometry.GetDistanceTo"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry metodu. Bu geometri ile belirtilen geometri arasındaki minimum mesafeyi hesaplar"
type: docs
weight: 230
url: /tr/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) geometrilerinin eşdeğer olmadığı görülmektedir. Geometrileri aynı uzamsal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


