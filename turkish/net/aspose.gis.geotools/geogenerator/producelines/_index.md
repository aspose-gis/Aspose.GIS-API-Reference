---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeoGenerator yöntemi. Belirli bir kapsam içinde, verilen sayıda rastgele öğe içeren yeni bir ILineString Enumerator oluşturur."
type: docs
weight: 10
url: /tr/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Belirli bir sayıda rastgele öğe içeren yeni bir ILineString Enumerator oluşturur, tümü verilen bir kapsam içinde.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | Extent | Belirtilen alan (bkz. [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Satır oluşturma seçenekleri (bkz. [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Dönüş Değeri

Satır dizisi (bkz. [`ILineString`](../../../aspose.gis.geometries/ilinestring/) enumerasyonu)

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Satır sayısı birden büyük olmalıdır. |
| NullReferenceException | Extent bir değere sahip olmalıdır (NULL olmamalıdır) |

### Ayrıca Bakınız

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


