---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Dataset मेथड। निर्दिष्ट नाम वाले लेयर को पढ़ने के लिए खोलता है"
type: docs
weight: 130
url: /hi/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

निर्दिष्ट नाम वाले लेयर को पढ़ने के लिए खोलता है।

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | खोलने के लिए लेयर का नाम। |
| विकल्प | DriverOptions | खोलने के विकल्प। |

### रिटर्न वैल्यू

पढ़ने के लिए खोला गया लेयर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | निर्दिष्ट नाम वाला लेयर मौजूद नहीं है; Options object इस डेटासेट के लिए गलत प्रकार का है। |
| ArgumentException | Options object इस डेटासेट के लिए गलत प्रकार का है। |
| ArgumentNullException | नाम `null` है। |
| [GisException](../../gisexception/) | लेयर से फीचर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


