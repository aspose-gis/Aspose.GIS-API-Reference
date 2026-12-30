---
title: "SimpleMarker.FeatureBasedConfiguration"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SimpleMarker özelliği. Bir özelliği render etmeden önce bu sembolizeri yapılandırmak için kullanılan bir geri çağırma."
type: docs
weight: 20
url: /tr/net/aspose.gis.rendering.symbolizers/simplemarker/featurebasedconfiguration/
---
## SimpleMarker.FeatureBasedConfiguration property

Bu sembolleyiciyi bir özelliği işleme almadan önce yapılandırmak için kullanılan bir geri çağırma.

```csharp
public Action<Feature, SimpleMarker> FeatureBasedConfiguration { get; set; }
```

## Açıklamalar

Bu geri çağırma, her özelliği render etmeden önce çağrılır. Render edilmek üzere olan bir özelliği ve bu sembolleyicinin bir klonunu kabul eder. Klonun özelliklerini değiştirerek, sembolleyicinin davranışı özelliklerin niteliklerine göre güncellenebilir.

### Ayrıca Bakınız

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleMarker](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simplemarker/)
* assembly [Aspose.GIS](../../../)


