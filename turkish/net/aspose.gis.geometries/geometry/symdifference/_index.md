---
title: "Geometry.SymDifference"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometri ile belirtilen bir geometri arasında simetrik farkı oluşturur"
type: docs
weight: 380
url: /tr/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

Bu geometri ile belirtilen geometri arasında simetrik fark oluşturur.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | IGeometry | Simetrik farkı hesaplamak için bir geometri. |

### Dönüş Değeri

Bu geometri ile bir argüman arasındaki simetrik farkı temsil eden bir geometri. Sonuç geometrisi, iki geometriden yalnızca birinde bulunan nokta kümesini içerir.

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


