---
title: "Sınıf LayeredSymbolizer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer sınıfı. Birden fazla diğer sembolleyiciyi render eden bir sembolleyici"
type: docs
weight: 4280
url: /tr/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Birden fazla diğer sembolizatörü render eden bir sembolizatör.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Yeni bir örnek oluşturur. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Yeni bir örnek oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Sembolleyicilerin sayısını alır. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Belirtilen dizindeki sembolleyiciyi alır. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Renderleme sırasını belirler. ByFeatures - özellik için tüm sembolleyicileri render eder, ardından bir sonraki özelliğe geçer. ByLayers - sembolleyici ile tüm özellikleri render eder, ardından bir sonraki sembolleyiciye geçer. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Belirtilen sembolleyiciyi ekler. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Koleksiyon içinde yineleme yapan bir enumerator döndürür. |

### Ayrıca Bakınız

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


