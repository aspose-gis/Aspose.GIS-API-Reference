---
title: "IGeometry.SymDifference"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry yöntemi. Bu geometri ile belirtilen bir geometri arasında simetrik fark oluşturur."
type: docs
weight: 330
url: /tr/net/aspose.gis.geometries/igeometry/symdifference/
---
## IGeometry.SymDifference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) geometrilerinin eşdeğer olmadığı görülmektedir. Geometrileri aynı uzamsal referans sistemine dönüştürmek için [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) kullanabilirsiniz. |

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


