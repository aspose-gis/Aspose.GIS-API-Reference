---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS for .NET API Referansı"
description: "TopoJsonOptions özelliği. Çıktı TopoJSON'da koordinatları kuantize etmek ve yayları deltaencode kullanmak için kullanılacak kuantizasyon sayısını belirtir"
type: docs
weight: 50
url: /tr/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Çıktı TopoJSON'da koordinatları kantitlemek ve yayları delta kodlamak için kullanılacak kantitleme sayısını belirtir.

```csharp
public int? QuantizationNumber { get; set; }
```

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Argüman iki'den küçüktür. |

## Açıklamalar

Bu bir yazma seçeneğidir - okuma üzerinde etkisi yoktur. Bu seçenek, [`Transform`](../transform/) ile karşılıklı olarak birbirini dışlar - bu iki seçenekten yalnız biri `null` olmamalıdır. Eğer bu `null` değilse - çıktı TopoJSON koordinatları belirtilen kuantizasyon sayısı ile kuantize edilir ve yaylar delta-encoded olur. Kuantizasyon sayısı, ortaya çıkan kuantize koordinatlarda boyut başına ifade edilebilir maksimum değer sayısını belirler; genellikle onun bir katı seçilir. Varsayılan değer `null`.

### Ayrıca Bakınız

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


