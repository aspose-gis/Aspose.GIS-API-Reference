---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "RasterLayer मेथड। आकार रूप और बैंड मास्क का उपयोग करके रास्टर लेयर को क्रॉप करता है।"
type: docs
weight: 110
url: /hi/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

शेप फ़ॉर्म (और बैंड मास्क) का उपयोग करके रास्टर लेयर को क्रॉप करता है।

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ज्यामिति | IGeometry | ज्यामिति ने आकार रूप को दर्शाया। |
| मास्क | Double[] | क्रॉप लेयर के लिए मास्क |

### रिटर्न वैल्यू

क्रॉप किया गया रास्टर लेयर। यदि कोई प्रतिच्छेदन नहीं मिला तो `null` लौटाता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्युमेंट null नहीं हो सकता। पैरामीटर नाम: geometry। |
| NotSupportedException | आर्ग्युमेंट polygon या surface से अलग नहीं हो सकता। पैरामीटर नाम: geometry। |
| InvalidOperationException | मूल लेयर कोई अन्य CropRasterLayer नहीं हो सकता। |
| [GisException](../../../aspose.gis/gisexception/) | लेयर को क्रॉप करते समय त्रुटि। |

### साथ ही देखें

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

बैंड मास्क का उपयोग करके रास्टर लेयर को क्रॉप करता है।

```csharp
public RasterLayer Crop(double[] masks)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मास्क | Double[] | क्रॉप लेयर के लिए मास्क |

### रिटर्न वैल्यू

क्रॉप किया गया रास्टर लेयर। यदि कोई प्रतिच्छेदन नहीं मिला तो `null` लौटाता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException |  |

### साथ ही देखें

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


