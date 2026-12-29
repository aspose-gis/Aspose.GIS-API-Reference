---
title: "क्लास LabelingRule"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Rendering.Labelings.LabelingRule क्लास। RuleBasedLabeling के लिए उपयोगकर्ता-परिभाषित नियम"
type: docs
weight: 4080
url: /hi/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

[`RuleBasedLabeling`](../rulebasedlabeling/) के लिए एक उपयोगकर्ता-परिभाषित नियम।

```csharp
public class LabelingRule
```

## गुण

| नाम | विवरण |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | निर्धारित करता है कि "filter-rule" फीचर पर लेबलिंग लागू करनी चाहिए या नहीं। यदि `true` लौटाता है तो लेबलिंग उपयोग की जाती है; अन्यथा, फीचर को छोड़ दिया जाता है। |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह नियम "else-rule" है या नहीं। |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह नियम "filter-rule" है या नहीं। |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | फीचर पर लागू करने के लिए लेबलिंग। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | एक नया नियम बनाता है जो फीचर पर लेबलिंग लागू करता है जब भी वह किसी भी फ़िल्टर नियम से मेल नहीं खाता। |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | एक नया नियम बनाता है जो फीचर पर लेबलिंग लागू करता है जब भी वह फ़िल्टर पास करता है। |

### साथ ही देखें

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


