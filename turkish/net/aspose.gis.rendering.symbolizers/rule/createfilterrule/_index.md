---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Rule yöntemi. Filtreyi geçtiğinde bir sembolleyiciyi özelliğe uygulayan yeni bir kural oluşturur"
type: docs
weight: 20
url: /tr/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Filtreyi geçtiğinde her zaman bir sembolleyiciyi özelliğe uygulayan yeni bir kural oluşturur.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filtre | Func`2 | Sembolleyicinin ne zaman kullanılacağını belirler. |
| symbolizer | VectorSymbolizer | Uygulanacak sembolleyici. |

### Dönüş Değeri

Yeni Rule nesnesi.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Filtre `null`. |

### Ayrıca Bakınız

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


