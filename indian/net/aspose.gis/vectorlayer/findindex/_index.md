---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorLayer मेथड। शर्त के अनुसार फ़ीचर इंडेक्स की खोज"
type: docs
weight: 140
url: /hi/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

शर्त के अनुसार एक [`Feature`](../../feature/) इंडेक्स की खोज।

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मैच | Func`2 | खोज के लिए प्रेडिकेट। |

### रिटर्न वैल्यू

पहले घटना का शून्य-आधारित सूचकांक जो एक [`Feature`](../../feature/) से मेल खाता है, जो *match* द्वारा परिभाषित शर्तों को पूरा करता है, यदि मिला; अन्यथा -1।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | यदि प्रेडिकेट null है। |

### साथ ही देखें

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


