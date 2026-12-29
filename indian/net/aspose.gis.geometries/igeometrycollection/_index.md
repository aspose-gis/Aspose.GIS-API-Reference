---
title: "इंटरफ़ेस IGeometryCollection"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Geometries.IGeometryCollection इंटरफ़ेस। एक IGeometryCollection एक IGeometry है जो एक या अधिक ज्यामितियों का संग्रह है।"
type: docs
weight: 2790
url: /hi/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

`IGeometryCollection` एक [`IGeometry`](../igeometry/) है जो एक या अधिक ज्यामितियों का संग्रह है।

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## गुण

| नाम | विवरण |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | इस संग्रह में ज्यामितियों की संख्या प्राप्त करता है। |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | निर्दिष्ट अनुक्रमांक पर एक [`IGeometry`](../igeometry/) प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | एक बिंदु खोजता है जो इस संग्रह की सतहों में से किसी एक पर होने की गारंटी देता है। |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | इस ज्यामिति की रेखाओं के रूप में प्रस्तुत बहुभुज प्राप्त करता है। |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | इस ज्यामिति की एक संपादन योग्य प्रति प्राप्त करता है। |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है। |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है। |

### साथ ही देखें

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


