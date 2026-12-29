---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "PrecisionModel मेथड। राउंडिंग प्रिसीजन मॉडल लौटाता है। राउंडिंग प्रिसीजन मॉडल के अनुसार केवल सीमित संख्या में अंक महत्वपूर्ण होते हैं"
type: docs
weight: 20
url: /hi/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

एक राउंडिंग प्रिसीजन मॉडल लौटाता है। राउंडिंग प्रिसीजन मॉडल के अनुसार केवल सीमित संख्या में अंक महत्वपूर्ण होते हैं।

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| significantDigits | Int32 | महत्वपूर्ण अंकों की संख्या। |

### रिटर्न वैल्यू

राउंडिंग प्रिसीजन मॉडल।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | महत्वपूर्ण अंकों की संख्या 0 से कम या 15 से अधिक है। |

## टिप्पणियाँ

जब किसी निर्देशांक पर लागू किया जाता है, तो सटीकता घटाने के लिए निम्न कोड उपयोग किया जाता है:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### साथ ही देखें

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


