---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "NumericFormat मेथड। संख्या को वैज्ञानिक नोटेशन के बिना फिक्स्डपॉइंट टेक्स्ट में बदलता है"
type: docs
weight: 20
url: /hi/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

एक संख्या को वैज्ञानिक संकेतन के बिना स्थिर-बिंदु पाठ में परिवर्तित करता है।

```csharp
public static NumericFormat Flat(int significantDigits)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| significantDigits | Int32 | महत्वपूर्ण अंकों की संख्या। अधिकतम उपलब्ध प्रिसीजन "308" है |

### रिटर्न वैल्यू

राउंडिंग प्रिसीजन स्पेसिफायर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | महत्वपूर्ण अंकों की संख्या 0 से कम या 308 से अधिक है। |

## टिप्पणियाँ

आंतरिक रूप से कोड WKT के लिए संख्या स्ट्रिंग्स उत्पन्न कर रहा है इस प्रकार: coordinate.ToString("0.##..", CultureInfo.InvariantCulture) निर्णय।

### साथ ही देखें

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


