---
title: "Geometry.Difference"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Belirtilen bir geometriyi bu geometriden çıkarır"
type: docs
weight: 180
url: /tr/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

Belirtilen bir geometriyi bu geometriden çıkarır.

```csharp
public IGeometry Difference(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Çıkarılacak bir geometri. |

### Dönüş Değeri

Bu geometri ile bir argüman arasındaki farkı temsil eden bir geometri. Sonuç geometrisi, bu geometride bulunan ancak argümanda bulunmayan nokta kümesini içerir.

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


