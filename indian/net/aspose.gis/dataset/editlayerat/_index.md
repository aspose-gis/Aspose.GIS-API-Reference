---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Dataset method. निर्दिष्ट नाम वाले लेयर को संपादन के लिए खोलता है"
type: docs
weight: 100
url: /hi/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

निर्दिष्ट नाम वाले लेयर को संपादन के लिए खोलता है।

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| index | Int32 | संपादन के लिए लेयर का अनुक्रमांक। |
| विकल्प | DriverOptions | खोलने के विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | नई ज्यामितियों के लिए स्पैशियल रेफरेंस सिस्टम। |

### रिटर्न वैल्यू

लेयर संपादन के लिए खोला गया।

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
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


