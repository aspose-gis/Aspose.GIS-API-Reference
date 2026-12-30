---
title: "NumericFormat sınıfı"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.NumericFormat sınıfı. NumericFormat, metinde yaygın sayısal tipleri biçimlendirmek için kullanılır"
type: docs
weight: 3440
url: /tr/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat`, metinde yaygın sayısal tipleri biçimlendirmek için kullanılır.

```csharp
public abstract class NumericFormat
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Bir sayısal değeri dizeye dönüştürür ve aynı sayısal değere geri ayrıştırılmasını sağlamaya çalışır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Bir sayıyı bilimsel gösterim olmadan sabit noktalı metne dönüştürür. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Bir sayıyı, sayının türüne ve bir hassasiyet belirteci olup olmamasına bağlı olarak sabit noktalı veya bilimsel gösterimden daha kompakt olana dönüştürür. Kullanılması önerilir. |

## Açıklamalar

`NumericFormat`'in üç türü vardır: General - sabit noktalı veya bilimsel gösterim. Bazı basamaklar anlamlıdır. RoundTrip - sabit noktalı veya bilimsel gösterim. En fazla basamak anlamlıdır. Flat - sabit noktalı gösterim. Bazı basamaklar anlamlıdır.  Bir `NumericFormat`, [`IGeometry`](../../aspose.gis.geometries/igeometry/) üzerine, [`AsText`](../../aspose.gis.geometries/igeometry/astext/) aracılığıyla, geometrinin Well-Known Text (WKT) temsiline dönüştürülürken sayısal formatı belirtmek için ayarlanabilir.

### Ayrıca Bakınız

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


