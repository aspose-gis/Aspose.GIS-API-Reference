---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeoGenerator yöntemi. Belirtilen bir kapsam içinde tüm yıldızları içeren bir dizi oluşturur"
type: docs
weight: 40
url: /tr/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Verilen bir kapsam içinde tümü bulunan bir yıldız dizisi oluşturur.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | Extent | Belirtilen alan (bkz. [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Poligon oluşturma seçenekleri (bkz. [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Dönüş Değeri

Yıldız dizisi (bkz. [`IPolygon`](../../../aspose.gis.geometries/ipolygon/) enumarasyonu)

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Yıldız sayısı birden büyük olmalıdır. |
| NullReferenceException | Extent bir değere sahip olmalıdır (NULL olmamalıdır) |
| ArgumentException | Minimum ve maksimum uzunluklar eşit olmamalı ve 3'ten büyük olmalıdır |
| ArgumentException | Maksimum uzunluk minimumdan büyük olmalıdır |

### Ayrıca Bakınız

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


