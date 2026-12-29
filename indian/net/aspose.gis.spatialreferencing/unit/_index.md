---
title: "क्लास Unit"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.Unit class. मापन इकाई का प्रतिनिधित्व करता है।"
type: docs
weight: 4740
url: /hi/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

माप इकाई को दर्शाता है।

```csharp
public class Unit : IdentifiableObject
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | नई इंस्टेंस बनाएं। |

## गुण

| नाम | विवरण |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | डिग्री दर्शाने वाला Unit प्राप्त करें। |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | मीटर दर्शाने वाला Unit प्राप्त करें। |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | रेडियन दर्शाने वाला Unit प्राप्त करें। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | मीटर में कारक, यदि यह लंबाई इकाई है, रेडियन में कारक, यदि यह कोण इकाई है। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | इस उदाहरण द्वारा वर्णित इकाई में तर्क को परिवर्तित करता है। |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | इस उदाहरण द्वारा वर्णित इकाई से तर्क को रेडियन या मीटर में परिवर्तित करता है। |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |

### साथ ही देखें

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


