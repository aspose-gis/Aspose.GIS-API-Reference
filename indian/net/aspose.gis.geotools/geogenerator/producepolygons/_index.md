---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeoGenerator मेथड। एक नया IPolygon Enumerator बनाता है जिसमें दिए गए संख्या में रैंडम आइटम होते हैं, सभी एक दिए गए एक्सटेंट के भीतर।"
type: docs
weight: 30
url: /hi/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

दिए गए संख्या में रैंडम आइटम्स के साथ एक नया IPolygon एन्यूमरेटर बनाता है, सभी एक निर्दिष्ट सीमा के भीतर होते हैं।

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| rect | Extent | निर्दिष्ट क्षेत्र (देखें [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | पॉलिगॉन निर्माण विकल्प (देखें [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### रिटर्न वैल्यू

पॉलिगॉन की एरे (देखें [`IPolygon`](../../../aspose.gis.geometries/ipolygon/) का एन्ह्यूमरेशन)

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | पॉलिगॉन की संख्या एक से अधिक होनी चाहिए। |
| NullReferenceException | Extent का मान होना चाहिए (NULL नहीं होना चाहिए) |
| ArgumentException | न्यूनतम और अधिकतम लंबाइयाँ असमान और 0 से बड़ी होनी चाहिए। |
| ArgumentException | अधिकतम लंबाई न्यूनतम से बड़ी होनी चाहिए |

### साथ ही देखें

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


