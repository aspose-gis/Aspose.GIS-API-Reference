---
title: "Sınıf RuleBasedSymbolizer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer sınıfı. Kullanıcı tanımlı kurallara göre bir sembolizörü özellik geometrilerine uygular"
type: docs
weight: 4380
url: /tr/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

Kullanıcı tanımlı kurallara göre bir sembolizatörü özellik geometrilerine uygular.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | Varsayılan yapıcı. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | Kuralların sayısını alır. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | Belirtilen indeksteki kuralı alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | Bir kural ekler. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Yeni bir [`Rule`](../rule/) ekler. |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | Herhangi bir filtreleme kuralına uymayan özelliklere uygulanacak bir sembolizör ekler. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | Kurallar arasında yineleme yapan bir enumerator döndürür. |

### Ayrıca Bakınız

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


