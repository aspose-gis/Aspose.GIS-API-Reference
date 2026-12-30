---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystemTransformation yöntemi. Geometrileri kaynak uzamsal referans sisteminden hedef uzamsal referans sistemine dönüştürür"
type: docs
weight: 40
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Geometrileri kaynak mekansal referans sisteminden hedef mekansal referans sistemine dönüştürür.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| geometri | IGeometry | Dönüştürülecek geometri. |

### Dönüş Değeri

Hedef uzamsal referans sisteminde yeni geometri.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Geometri `null`. |
| ArgumentException | Geometriler [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) `null` değil ve [`Source`](../source/) ile eşdeğer değil |
| [TransformationException](../../transformationexception/) | Dönüşüm başarısız oldu. |

### Ayrıca Bakınız

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


