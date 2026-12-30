---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS for .NET API Referansı"
description: "RuleBasedSymbolizer yöntemi. Yeni Rule ekler."
type: docs
weight: 40
url: /tr/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Yeni [`Rule`](../../rule/) ekler.

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filtre | Func`2 | Sembolizatörün bir özelliğe ne zaman uygulanacağını belirler. |
| symbolizer | VectorSymbolizer | *filter* true döndüğünde bir özelliğe uygulanacak sembolizatör. |

### Ayrıca Bakınız

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Bir kural ekler.

```csharp
public void Add(Rule rule)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kural | Rule | Eklenecek kural. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |

### Ayrıca Bakınız

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


