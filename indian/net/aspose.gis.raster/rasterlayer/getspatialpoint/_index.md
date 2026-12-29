---
title: "RasterLayer.GetSpatialPoint"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "RasterLayer मेथड। निर्दिष्ट कॉलम और पंक्ति को स्थानिक निर्देशांक में परिवर्तित करता है।"
type: docs
weight: 150
url: /hi/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

निर्दिष्ट कॉलम और पंक्ति को स्पैशियल निर्देशांक में परिवर्तित करता है।

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| cellX | Int32 | कॉलम (x-निर्देशांक) के लिए मान। क्रमांक 0 से शुरू होता है। |
| cellY | Int32 | पंक्ति (y-निर्देशांक) के लिए मान। क्रमांक 0 से शुरू होता है। |

### रिटर्न वैल्यू

कॉलम और पंक्ति दिए जाने पर ऊपरी बाएँ कोने का x-निर्देशांक लौटाता है।

## टिप्पणियाँ

यदि कोई भी पैरामीटर रास्टर के संबंधित आयाम की सीमा से बाहर पास किया जाता है, तो यह रास्टर के बाहर के निर्देशांक लौटाएगा, मानते हुए कि रास्टर की ग्रिड रास्टर की सीमाओं के बाहर भी लागू है।

### साथ ही देखें

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


