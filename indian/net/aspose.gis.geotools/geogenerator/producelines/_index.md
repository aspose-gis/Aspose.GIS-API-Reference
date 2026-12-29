---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeoGenerator मेथड। एक नया ILineString Enumerator बनाता है जिसमें दिए गए संख्या में रैंडम आइटम होते हैं, सभी एक दिए गए एक्सटेंट के भीतर।"
type: docs
weight: 10
url: /hi/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

दिए गए संख्या में रैंडम आइटम्स के साथ एक नया ILineString एन्यूमरेटर बनाता है, सभी एक निर्दिष्ट सीमा के भीतर होते हैं।

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| rect | Extent | निर्दिष्ट क्षेत्र (देखें [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | लाइन निर्माण विकल्प (देखें [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### रिटर्न वैल्यू

लाइन की एरे (देखें [`ILineString`](../../../aspose.gis.geometries/ilinestring/) का एन्ह्यूमरेशन)

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | लाइन की संख्या एक से अधिक होनी चाहिए। |
| NullReferenceException | Extent का मान होना चाहिए (NULL नहीं होना चाहिए) |

### साथ ही देखें

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


