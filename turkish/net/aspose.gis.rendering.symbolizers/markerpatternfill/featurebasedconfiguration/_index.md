---
title: "MarkerPatternFill.FeatureBasedConfiguration"
second_title: "Aspose.GIS for .NET API Referansı"
description: "MarkerPatternFill özelliği. Bir özelliği işleme almadan önce bu sembolleyiciyi yapılandırmak için kullanılan bir geri arama işlevi"
type: docs
weight: 20
url: /tr/net/aspose.gis.rendering.symbolizers/markerpatternfill/featurebasedconfiguration/
---
## MarkerPatternFill.FeatureBasedConfiguration property

Bu sembolleyiciyi bir özelliği işleme almadan önce yapılandırmak için kullanılan bir geri çağırma.

```csharp
public Action<Feature, MarkerPatternFill> FeatureBasedConfiguration { get; set; }
```

## Açıklamalar

Bu geri çağırma, her özelliği render etmeden önce çağrılır. Render edilmek üzere olan bir özelliği ve bu sembolleyicinin bir klonunu kabul eder. Klonun özelliklerini değiştirerek, sembolleyicinin davranışı özelliklerin niteliklerine göre güncellenebilir.

### Ayrıca Bakınız

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerPatternFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markerpatternfill/)
* assembly [Aspose.GIS](../../../)


