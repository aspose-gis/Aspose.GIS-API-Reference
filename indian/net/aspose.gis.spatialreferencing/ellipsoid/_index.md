---
title: "क्लास Ellipsoid"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.Ellipsoid क्लास। Ellipsoid पृथ्वी का अनुमान लगाने वाला एक अण्डाकार दर्शाता है।"
type: docs
weight: 4520
url: /hi/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

एलिप्सॉइड एक एलिप्सॉइड को दर्शाता है, जो पृथ्वी का अनुमान लगाता है।

```csharp
public class Ellipsoid : IdentifiableObject
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | नया Ellipsoid बनाता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Airy अण्डाकार। |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | GRS 1980 अण्डाकार। |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | WGS 72 अण्डाकार। |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | WGS 84 अण्डाकार। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | अण्डाकार का उलटा सपाटीकरण। यदि यह एक गोला है तो 0। |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | जाँचता है कि यह अण्डाकार एक गोला है या नहीं। |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | जाँचता है कि अण्डाकार मान्य है या नहीं: इसकी अर्ध-प्रमुख अक्ष 0 से अधिक है और उलटा सपाटीकरण सकारात्मक या 0 के बराबर है। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | अण्डाकार की अर्ध-प्रमुख अक्ष। |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | अण्डाकार की अर्ध-लघु अक्ष। यदि यह एक गोला है तो यह अर्ध-प्रमुख अक्ष के बराबर होती है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | निर्धारित करता है कि दो अण्डाकार समान हैं या नहीं। यदि अण्डाकार A अण्डाकार B के बराबर है, तो उनके अर्ध-प्रमुख अक्ष और उलटा सपाटीकरण समान होते हैं। |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | निर्धारित करता है कि दो अण्डाकार समान हैं या नहीं। यदि अण्डाकार A अण्डाकार B के बराबर है, तो उनके अर्ध-प्रमुख अक्ष और उलटा सपाटीकरण समान होते हैं। |

### साथ ही देखें

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


