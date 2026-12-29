---
title: "GeoGenerator.ProducePoints"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeoGenerator मेथड। निर्दिष्ट क्षेत्र से संबंधित बिंदुओं की एक एरे बनाता है"
type: docs
weight: 20
url: /hi/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

निर्दिष्ट क्षेत्र से संबंधित बिंदुओं की एक एरे बनाता है।

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| rect | Extent | निर्दिष्ट क्षेत्र (देखें [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | बिंदु निर्माण विकल्प (देखें [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### रिटर्न वैल्यू

बिंदुओं की एरे (देखें [`IGeometry`](../../../aspose.gis.geometries/igeometry/) की सूची)।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | बिंदुओं की संख्या एक से अधिक होनी चाहिए। |
| NullReferenceException | Extent में एक मान होना चाहिए (NULL नहीं होना चाहिए)। |

### साथ ही देखें

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


