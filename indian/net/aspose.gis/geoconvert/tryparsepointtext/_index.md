---
title: "GeoConvert.TryParsePointText"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeoConvert मेथड। स्ट्रिंग जिसमें निर्देशांक होते हैं, को IPoint ऑब्जेक्ट में परिवर्तित करता है। रिटर्न वैल्यू यह दर्शाती है कि परिवर्तन सफल हुआ या विफल।"
type: docs
weight: 30
url: /hi/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

निर्देशांक वाली स्ट्रिंग को IPoint ऑब्जेक्ट में परिवर्तित करता है। रिटर्न मान यह दर्शाता है कि परिवर्तन सफल हुआ या विफल।

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाठ | String | एक स्ट्रिंग जिसमें परिवर्तित करने के लिए निर्देशांक होते हैं। स्ट्रिंग में अक्षांश और देशांतर दोनों निर्देशांक होने चाहिए। निर्देशांक को व्हाइटस्पेस, कॉमा या सेमीकोलन द्वारा अलग किया जाना चाहिए। |
| बिंदु | IPoint& | जब यह मेथड रिटर्न करता है, तो इसमें पार्स किए गए निर्देशांक वाले IPoint ऑब्जेक्ट होते हैं, यदि रूपांतरण सफल रहा, अन्यथा यदि रूपांतरण विफल हुआ तो null होता है। |

### रिटर्न वैल्यू

यदि टेक्स्ट सफलतापूर्वक पार्स किया गया तो True, अन्यथा False।

## टिप्पणियाँ

उदाहरण: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535"।

### साथ ही देखें

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


