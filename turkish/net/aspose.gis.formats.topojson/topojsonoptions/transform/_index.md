---
title: "TopoJsonOptions.Transform"
second_title: "Aspose.GIS for .NET API Referansı"
description: "TopoJsonOptions özelliği. Çıktı TopoJSON'da koordinatları kuantize etmek ve yayları deltaencode kullanmak için kullanılacak dönüşüm nesnesini belirtir"
type: docs
weight: 60
url: /tr/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Çıktı TopoJSON'da koordinatları kantitlemek ve yayları delta kodlamak için kullanılacak dönüştürme nesnesini belirtir.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Açıklamalar

Bu bir yazma seçeneğidir - okuma üzerinde etkisi yoktur. Bu seçenek, [`QuantizationNumber`](../quantizationnumber/) ile karşılıklı olarak birbirini dışlar - bu iki seçenekten yalnız biri `null` olmamalıdır. Eğer bu `null` değilse - çıktı TopoJSON koordinatları belirtilen dönüşüm nesnesi ile kuantize edilir ve yaylar delta-encoded olur. Dönüşüm nesnesi hakkında daha fazla ayrıntı için TopoJSON spesifikasyonuna bakın. Varsayılan değer `null`.

### Ayrıca Bakınız

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


