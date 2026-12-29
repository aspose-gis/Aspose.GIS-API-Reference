---
title: "NumericFormat.General"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "NumericFormat मेथड। संख्या को अधिक कॉम्पैक्ट फॉर्मेट में बदलता है, चाहे वह फिक्स्डपॉइंट हो या वैज्ञानिक नोटेशन, संख्या के प्रकार और प्रिसीजन स्पेसिफायर की उपस्थिति पर निर्भर करता है। उपयोग करने की सिफारिश की जाती है"
type: docs
weight: 30
url: /hi/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

संख्या को उसके प्रकार और सटीकता संकेतक की उपस्थिति के आधार पर स्थिर-बिंदु या वैज्ञानिक संकेतन में से अधिक संक्षिप्त रूप में परिवर्तित करता है। उपयोग करने की अनुशंसा की जाती है।

```csharp
public static NumericFormat General(int precision = 0)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| precision | Int32 | प्रिसीजन यह निर्धारित करता है कि परिणाम स्ट्रिंग में अधिकतम कितने महत्वपूर्ण अंक हो सकते हैं। यदि प्रिसीजन शून्य है, तो मान "15" उपयोग किया जाता है। अधिकतम उपलब्ध प्रिसीजन "17" है। |

### रिटर्न वैल्यू

जनरल फ़ॉर्मेट स्पेसिफायर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | महत्वपूर्ण अंकों की संख्या 0 से कम या 17 से अधिक नहीं होनी चाहिए। |

## टिप्पणियाँ

आंतरिक रूप से कोड WKT के लिए नंबर स्ट्रिंग्स जनरेट कर रहा है: coordinate.ToString("G", CultureInfo.InvariantCulture)।

### साथ ही देखें

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


