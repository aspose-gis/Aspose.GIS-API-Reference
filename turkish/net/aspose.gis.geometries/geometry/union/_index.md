---
title: "Geometry.Union"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometriyi ve belirtilen bir geometriyi birleştirir"
type: docs
weight: 440
url: /tr/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

Bu geometriyi ve belirtilen geometriyi birleştirir.

```csharp
public IGeometry Union(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Birlikte birleştirilecek geometri. |

### Dönüş Değeri

Bu geometri ile bir argümanın birleşimini temsil eden bir geometri. Sonuç geometrisi, bu geometri ya da argümanda bulunan nokta kümesini içerir.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | *other* `null` değerindedir. |
| ArgumentException | Geometrilerden biri, işlemin tamamlanamamasına neden olacak şekilde geçersiz. |
| ArgumentException | Geometrilerin [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) eşdeğer değildir. Geometrileri aynı mekansal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


