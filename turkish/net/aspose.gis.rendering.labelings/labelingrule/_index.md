---
title: "Sınıf LabelingRule"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Rendering.Labelings.LabelingRule sınıfı. RuleBasedLabeling için kullanıcı tanımlı bir kural"
type: docs
weight: 4080
url: /tr/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

[`RuleBasedLabeling`](../rulebasedlabeling/) için kullanıcı tanımlı bir kural.

```csharp
public class LabelingRule
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Belirler "filter-rule" özelliğe etiket uygulayıp uygulamayacağını. `true` dönerse etiketleme kullanılır; aksi takdirde özellik atlanır. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Bu kuralın "else-rule" olup olmadığını gösteren bir değer alır. |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Bu kuralın "filter-rule" olup olmadığını gösteren bir değer alır. |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Özelliğe uygulanacak etiketleme. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Filtre kuralıyla eşleşmediğinde özelliğe bir etiketleme uygulayan yeni bir kural oluşturur. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Filtreyi geçtiğinde özelliğe bir etiketleme uygulayan yeni bir kural oluşturur. |

### Ayrıca Bakınız

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


