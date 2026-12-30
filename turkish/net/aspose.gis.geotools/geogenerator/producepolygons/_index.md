---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeoGenerator yöntemi. Belirli bir kapsam içinde, verilen sayıda rastgele öğe içeren yeni bir IPolygon Enumerator oluşturur."
type: docs
weight: 30
url: /tr/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Belirli bir sayıda rastgele öğe içeren yeni bir IPolygon Enumerator oluşturur, tümü verilen bir kapsam içinde.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | Extent | Belirtilen alan (bkz. [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Poligon oluşturma seçenekleri (bkz. [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Dönüş Değeri

Poligon dizisi (bkz. [`IPolygon`](../../../aspose.gis.geometries/ipolygon/) enumerasyonu)

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Poligon sayısı birden büyük olmalıdır. |
| NullReferenceException | Extent bir değere sahip olmalıdır (NULL olmamalıdır) |
| ArgumentException | Minimum ve maksimum uzunluklar eşit olmamalı ve 0'dan büyük olmalıdır. |
| ArgumentException | Maksimum uzunluk minimumdan büyük olmalıdır |

### Ayrıca Bakınız

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


