---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "RuleBasedLabeling मेथड। जोड़ता है नया LabelingRule"
type: docs
weight: 40
url: /hi/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

नया जोड़ता है [`LabelingRule`](../../labelingrule/).

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| फ़िल्टर | Func`2 | निर्धारित करता है कब लेबलिंग लागू होनी चाहिए एक फीचर पर। |
| लेबलिंग | लेबलिंग | लेबलिंग लागू करने के लिए एक फीचर पर जब *filter* `true` लौटाता है। |

### साथ ही देखें

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

एक नियम जोड़ता है।

```csharp
public void Add(LabelingRule rule)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नियम | LabelingRule | जोड़ने के लिए नियम। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |

### साथ ही देखें

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


