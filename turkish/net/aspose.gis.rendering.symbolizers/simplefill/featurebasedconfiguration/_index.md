---
title: "SimpleFill.FeatureBasedConfiguration"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SimpleFill özelliği. Bir geri çağırma, bir özelliği render etmeden önce bu sembolleyiciyi yapılandırmak için kullanılır."
type: docs
weight: 20
url: /tr/net/aspose.gis.rendering.symbolizers/simplefill/featurebasedconfiguration/
---
## SimpleFill.FeatureBasedConfiguration property

Bu sembolleyiciyi bir özelliği işleme almadan önce yapılandırmak için kullanılan bir geri çağırma.

```csharp
public Action<Feature, SimpleFill> FeatureBasedConfiguration { get; set; }
```

## Açıklamalar

Bu geri çağırma, her özelliği render etmeden önce çağrılır. Render edilmek üzere olan bir özelliği ve bu sembolleyicinin bir klonunu kabul eder. Klonun özelliklerini değiştirerek, sembolleyicinin davranışı özelliklerin niteliklerine göre güncellenebilir.

### Ayrıca Bakınız

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simplefill/)
* assembly [Aspose.GIS](../../../)


