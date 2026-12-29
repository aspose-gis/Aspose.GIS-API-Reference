---
title: "क्लास GeographicDatum"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.GeographicDatum क्लास। Geographic datum लंबाई और अक्षांश को पृथ्वी पर किसी विशिष्ट स्थान से जोड़ता है।"
type: docs
weight: 4570
url: /hi/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

भौगोलिक डेटम लंबाई और अक्षांश को पृथ्वी पर किसी विशेष स्थान से जोड़ता है।

```csharp
public class GeographicDatum : IdentifiableObject
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | नया इंस्टेंस बनाता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | ETRS 89 datum। |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | NAD 83 datum। |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | OSGB 1936 datum। |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | WGS 72 datum। |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | WGS 84 datum। |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | Ellipsoid, इस datum में पृथ्वी का अनुमान लगाने के लिए उपयोग किया जाता है। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | BursaWolfParamters जो इस datum में निर्देशांक को WGS84 datum में निर्देशांक में बदलने के लिए उपयोग किए जा सकते हैं। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | निर्धारित करता है कि दो datum समान हैं या नहीं। समान datum के समान निर्देशांक पृथ्वी पर एक ही स्थान से मेल खाते हैं। समान datum के कुछ पैरामीटर अलग हो सकते हैं, उदाहरण के लिए [`Name`](../identifiableobject/name/). |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | निर्धारित करता है कि दो datum समान हैं या नहीं। समान datum के समान निर्देशांक पृथ्वी पर एक ही स्थान से मेल खाते हैं। समान datum के कुछ पैरामीटर अलग हो सकते हैं, उदाहरण के लिए [`Name`](../identifiableobject/name/). |

### साथ ही देखें

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


