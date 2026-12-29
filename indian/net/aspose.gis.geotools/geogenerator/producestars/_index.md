---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeoGenerator मेथड। दिए गए एक्सटेंट के भीतर सभी सितारों की एक एरे बनाता है"
type: docs
weight: 40
url: /hi/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

एक निर्दिष्ट सीमा के भीतर सभी सितारों की एक एरे बनाता है।

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| rect | Extent | निर्दिष्ट क्षेत्र (देखें [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | बहुभुज निर्माण विकल्प (देखें [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### रिटर्न वैल्यू

सितारों की एरे (देखें [`IPolygon`](../../../aspose.gis.geometries/ipolygon/) की सूची)

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | सितारों की संख्या एक से अधिक होनी चाहिए। |
| NullReferenceException | Extent का मान होना चाहिए (NULL नहीं होना चाहिए) |
| ArgumentException | न्यूनतम और अधिकतम लंबाइयों का असमान होना और 3 से अधिक होना आवश्यक है |
| ArgumentException | अधिकतम लंबाई न्यूनतम से बड़ी होनी चाहिए |

### साथ ही देखें

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


