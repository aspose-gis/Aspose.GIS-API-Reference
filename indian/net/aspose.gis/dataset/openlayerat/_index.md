---
title: "Dataset.OpenLayerAt"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Dataset मेथड। निर्दिष्ट इंडेक्स पर लेयर को पढ़ने के लिए खोलता है"
type: docs
weight: 140
url: /hi/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

निर्दिष्ट इंडेक्स पर लेयर को पढ़ने के लिए खोलता है।

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| index | Int32 | खोलने के लिए लेयर का इंडेक्स। |
| विकल्प | DriverOptions | खोलने के विकल्प। |

### रिटर्न वैल्यू

पढ़ने के लिए खोला गया लेयर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options object इस डेटासेट के लिए गलत प्रकार का है। |
| ArgumentOutOfRangeException | इंडेक्स सीमा से बाहर है |
| ArgumentException | Options object इस डेटासेट के लिए गलत प्रकार का है। |
| [GisException](../../gisexception/) | लेयर से फीचर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


