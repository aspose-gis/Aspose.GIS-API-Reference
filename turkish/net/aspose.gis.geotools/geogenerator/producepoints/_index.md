---
title: "GeoGenerator.ProducePoints"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeoGenerator yöntemi. Belirtilen alana ait bir dizi nokta oluşturur"
type: docs
weight: 20
url: /tr/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Belirtilen alana ait bir nokta dizisi oluşturur.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | Extent | Belirtilen alan (bkz. [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Nokta oluşturma seçenekleri (bkz. [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Dönüş Değeri

Nokta dizisi (bkz. [`IGeometry`](../../../aspose.gis.geometries/igeometry/) enumarasyonu).

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Nokta sayısı birden büyük olmalıdır. |
| NullReferenceException | Extent bir değer içermelidir (NULL olmamalıdır). |

### Ayrıca Bakınız

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


