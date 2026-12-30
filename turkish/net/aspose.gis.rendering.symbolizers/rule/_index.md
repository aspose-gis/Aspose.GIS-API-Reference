---
title: "Sınıf Rule"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Rendering.Symbolizers.Rule sınıfı. RuleBasedSymbolizer için kullanıcı tanımlı bir kural."
type: docs
weight: 4370
url: /tr/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

[`RuleBasedSymbolizer`](../rulebasedsymbolizer/) için kullanıcı tanımlı bir kural.

```csharp
public class Rule
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Determines if \"filter-rule\" öğesinin özelliğe sembolleyici uygulayıp uygulamayacağını belirler. `true` dönerse sembolleyici kullanılır; aksi takdirde özellik atlanır. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Bu kuralın "else-rule" olup olmadığını gösteren bir değer alır. |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Bu kuralın "filter-rule" olup olmadığını gösteren bir değer alır. |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Özelliğe uygulanacak sembolleyici. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Filtre kuralıyla eşleşmediğinde her zaman bir sembolleyiciyi özelliğe uygulayan yeni bir kural oluşturur. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Filtreyi geçtiğinde her zaman bir sembolleyiciyi özelliğe uygulayan yeni bir kural oluşturur. |

### Ayrıca Bakınız

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


