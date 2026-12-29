---
title: "क्लास Rule"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Rendering.Symbolizers.Rule क्लास। RuleBasedSymbolizer के लिए उपयोगकर्ता परिभाषित नियम।"
type: docs
weight: 4370
url: /hi/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

[`RuleBasedSymbolizer`](../rulebasedsymbolizer/) के लिए उपयोगकर्ता-परिभाषित नियम।

```csharp
public class Rule
```

## गुण

| नाम | विवरण |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | निर्धारित करता है कि \"filter-rule\" को फीचर पर सिम्बोलाइज़र लागू करना चाहिए या नहीं। यदि `true` लौटाता है तो सिम्बोलाइज़र उपयोग किया जाता है; अन्यथा, फीचर को छोड़ दिया जाता है। |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह नियम "else-rule" है या नहीं। |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह नियम "filter-rule" है या नहीं। |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | फीचर पर लागू करने के लिए सिम्बोलाइज़र। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | एक नया नियम बनाता है जो सिम्बोलाइज़र को फीचर पर तब लागू करता है जब वह किसी भी फ़िल्टर नियम से मेल नहीं खाता। |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | एक नया नियम बनाता है जो सिम्बोलाइज़र को फीचर पर तब लागू करता है जब वह फ़िल्टर पास करता है। |

### साथ ही देखें

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


