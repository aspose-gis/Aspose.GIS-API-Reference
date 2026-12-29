---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Rule मेथड। नया नियम बनाता है जो फीचर पर सिम्बोलाइज़र लागू करता है जब वह फ़िल्टर पास करता है"
type: docs
weight: 20
url: /hi/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

एक नया नियम बनाता है जो सिम्बोलाइज़र को फीचर पर तब लागू करता है जब वह फ़िल्टर पास करता है।

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| फ़िल्टर | Func`2 | निर्धारित करता है कि सिम्बोलाइज़र कब उपयोग किया जाना चाहिए। |
| सिंबोलाइज़र | VectorSymbolizer | लागू करने के लिए सिम्बोलाइज़र। |

### रिटर्न वैल्यू

The नया Rule ऑब्जेक्ट।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | फ़िल्टर `null` है। |

### साथ ही देखें

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


