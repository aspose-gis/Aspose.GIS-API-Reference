---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "RuleBasedSymbolizer मेथड। नया Rule जोड़ता है।"
type: docs
weight: 40
url: /hi/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

नया [`Rule`](../../rule/) जोड़ता है।

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| फ़िल्टर | Func`2 | निर्धारित करता है कि कब सिंबलाइज़र को फीचर पर लागू किया जाना चाहिए। |
| सिंबोलाइज़र | VectorSymbolizer | *filter* true लौटाने पर फीचर पर लागू करने के लिए सिंबलाइज़र। |

### साथ ही देखें

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

एक नियम जोड़ता है।

```csharp
public void Add(Rule rule)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नियम | Rule | जोड़ने के लिए नियम। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |

### साथ ही देखें

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


