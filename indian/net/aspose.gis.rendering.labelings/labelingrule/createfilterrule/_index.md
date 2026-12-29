---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "LabelingRule मेथड। एक नया नियम बनाता है जो फीचर पर लेबलिंग लागू करता है जब भी वह फ़िल्टर पास करता है"
type: docs
weight: 20
url: /hi/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

एक नया नियम बनाता है जो फीचर पर लेबलिंग लागू करता है जब भी वह फ़िल्टर पास करता है।

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| फ़िल्टर | Func`2 | निर्धारित करता है कि लेबलिंग कब उपयोग की जानी चाहिए। |
| लेबलिंग | लेबलिंग | लागू करने के लिए लेबलिंग। |

### रिटर्न वैल्यू

नया LabelingRule ऑब्जेक्ट।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | फ़िल्टर `null` है। |

### साथ ही देखें

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


