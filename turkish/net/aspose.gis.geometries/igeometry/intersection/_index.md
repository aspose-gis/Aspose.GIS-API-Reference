---
title: "IGeometry.Intersection"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry metodu. Bu geometri ile belirtilen geometri arasında bir kesişim oluşturur"
type: docs
weight: 260
url: /tr/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

Bu geometri ile belirtilen geometri arasında bir kesişim oluşturur.

```csharp
public IGeometry Intersection(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Kesişimi hesaplamak için bir geometri. |

### Dönüş Değeri

Bu geometri ile bir argümanın kesişimini temsil eden bir geometri. Sonuç geometri, bu geometri ve argümanda bulunan nokta kümesini içerir.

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


