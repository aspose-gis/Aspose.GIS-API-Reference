---
title: "IGeometry.Difference"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry metodu. Belirtilen bir geometriyi bu geometriden çıkarır"
type: docs
weight: 170
url: /tr/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) geometrilerinin eşdeğer olmadığı görülmektedir. Geometrileri aynı uzamsal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


