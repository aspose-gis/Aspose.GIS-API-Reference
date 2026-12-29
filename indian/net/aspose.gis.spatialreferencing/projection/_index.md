---
title: "क्लास Projection"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.Projection क्लास। एक प्रोजेक्शन विधि का प्रतिनिधित्व करता है जिसमें पैरामीटर होते हैं जो लंबाई और अक्षांश को x y में बदलते हैं।"
type: docs
weight: 4690
url: /hi/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

एक प्रोजेक्शन विधि को पैरामीटरों के साथ दर्शाता है, जो (लंबाई, अक्षांश) को (x, y) में रूपांतरित करती है।

```csharp
public class Projection : IdentifiableObject
```

## गुण

| नाम | विवरण |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | कोणीय पैरामीटरों के लिए उपयोग की जाने वाली इकाई। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | रेखीय पैरामीटरों के लिए उपयोग की जाने वाली इकाई। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | इस प्रोजेक्शन को दिए गए पैरामीटरों के नामों का एक एनेरेबल संग्रह प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | इस प्रोजेक्शन के निर्दिष्ट नाम वाले पैरामीटर को प्राप्त करता है। |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | निर्धारित करता है कि दो प्रोजेक्शन समान हैं या नहीं। समान प्रोजेक्शन (longitude, latitude) को (x, y) में उसी प्रकार मैप करते हैं। |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | इस प्रोजेक्शन के निर्दिष्ट नाम वाले पैरामीटर को प्राप्त करता है। यदि ऐसा कोई पैरामीटर नहीं है - तो `null` लौटाता है। |

### साथ ही देखें

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


