---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeoConvert मेथड। स्ट्रिंग जिसमें निर्देशांक होते हैं उसे IPoint ऑब्जेक्ट में बदलता है"
type: docs
weight: 20
url: /hi/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

निर्देशांक वाली स्ट्रिंग को IPoint ऑब्जेक्ट में परिवर्तित करता है।

```csharp
public static IPoint ParsePointText(string text)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाठ | String | एक स्ट्रिंग जिसमें परिवर्तित करने के लिए निर्देशांक होते हैं। स्ट्रिंग में अक्षांश और देशांतर दोनों निर्देशांक होने चाहिए। निर्देशांक को व्हाइटस्पेस, कॉमा या सेमीकोलन द्वारा अलग किया जाना चाहिए। |

### रिटर्न वैल्यू

इनपुट स्ट्रिंग के बराबर निर्देशांक वाला IPoint ऑब्जेक्ट।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [GisException](../../gisexception/) |  |

## टिप्पणियाँ

उदाहरण: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535"।

### साथ ही देखें

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


