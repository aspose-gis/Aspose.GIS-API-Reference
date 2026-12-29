---
title: "VectorLayer.Item"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorLayer प्रॉपर्टी। निर्दिष्ट इंडेक्स पर फीचर प्राप्त करता है"
type: docs
weight: 70
url: /hi/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

निर्दिष्ट इंडेक्स पर [`Feature`](../../feature/) प्राप्त करता है।

```csharp
public virtual Feature this[int index] { get; }
```

| पैरामीटर | विवरण |
| --- | --- |
| index | फ़ीचर का सूचकांक। |

### Property Value

यह [`Feature`](../../feature/)।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यदि लेयर केवल-लिखने के लिए खोला गया हो तो यह फेंका जाता है। |
| ArgumentOutOfRangeException | इंडेक्स सीमा से बाहर है। |
| [GisException](../../gisexception/) | फ़ाइल से फीचर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


