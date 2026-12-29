---
title: "वर्ग ProjectedSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem वर्ग। प्रोजेक्टेड SRS, भौगोलिक SRS पर प्रोजेक्शन लागू करने का परिणाम है। एक प्रोजेक्टेड SRS दो‑आयामी या तीन‑आयामी हो सकता है। यदि प्रोजेक्टेड SRS तीन‑आयामी है तो यह वास्तव में दो‑आयामी प्रोजेक्टेड SRS और एक‑आयामी वर्टिकल SRS का संयुक्त SRS होता है।"
type: docs
weight: 4670
url: /hi/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

प्रोजेक्टेड SRS एक प्रोजेक्शन को भौगोलिक SRS पर लागू करने का परिणाम है। एक प्रोजेक्टेड SRS दो-आयामी या तीन-आयामी हो सकता है। यदि प्रोजेक्टेड SRS तीन-आयामी है, तो यह वास्तव में दो-आयामी प्रोजेक्टेड SRS और एक-आयामी वर्टिकल SRS का एक कम्पाउंड SRS होता है।

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## गुण

| नाम | विवरण |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | इकाई, जो इस SRS में कोणीय मानों और [`Projection`](./projection/) के कोणीय पैरामीटरों के लिए उपयोग की जाती है। यह [`Base`](./base/) की कोणीय इकाई से मेल खाती है। |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | इस SRS को [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`IsCompound`](../spatialreferencesystem/iscompound/) का उपयोग करें। |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | इस SRS को [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | इस SRS को [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | इस SRS को [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | इसे लौटाएँ। |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | इस SRS को [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) में परिवर्तित करके लौटाता है। यह जानने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | इस SRS में अक्षों का क्रम। यदि यह SRS मान्य नहीं है और अक्षों की दिशा गलत है, तो Invalid लौटाया जाता है। |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | भौगोलिक SRS जिससे इस SRS को प्राप्त करने के लिए [`Projection`](./projection/) लागू किया गया था। |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | इस SRS में आयामों की गिनती लौटाता है। प्रोजेक्टेड SRS के लिए यह हो सकता है: दो - यदि यह एकल प्रोजेक्टेड SRS है। तीन - यदि यह संयुक्त SRS है, जिसमें एकल दो‑आयामी प्रोजेक्टेड SRS और वर्टिकल SRS शामिल हैं, जो तीसरा आयाम जोड़ते हैं। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | इस SRS का भौगोलिक डेटम लौटाता है। |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | सही लौटाता है, क्योंकि प्रोजेक्टेड SRS हमेशा प्राइम मेरिडियन रखता है। |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | सही लौटाता है, क्योंकि प्रोजेक्टेड SRS हमेशा प्राइम मेरिडियन रखता है। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | यह बताता है कि यह SRS संयुक्त (दो SRS का संघ) है या नहीं। संयुक्त SRS में निम्नलिखित संयोजन मान्य माने जाते हैं: Geographic SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Geographic होगा। Projected SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Projected होगा। यदि SRS के संयोजन भिन्न होते हैं, तो संयुक्त SRS का प्रकार Unknown होगा। |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | यह बताता है कि यह SRS एकल है (दो SRS का संघ नहीं)। |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | `[`Validate`](../spatialreferencesystem/validate/)` के समान, लेकिन त्रुटि संदेश नहीं लौटाता। |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | इकाई, जो इस SRS में रैखिक आयामों और [`Projection`](./projection/) के रैखिक पैरामीटरों के लिए उपयोग की जाती है। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | इस SRS का प्राइम मेरिडियन लौटाता है। |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | प्रोजेक्शन, जो इस SRS को प्राप्त करने के लिए [`Base`](./base/) पर लागू किया गया था। |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Projected लौटाता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | इस SRS का प्रतिनिधित्व WKT स्ट्रिंग के रूप में लौटाता है। परिणामस्वरूप WKT स्ट्रिंग OGC 01-009 विनिर्देशन से मेल खाएगी, आमतौर पर इसे "WKT1" कहा जाता है। |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | आयाम का वर्णन करने वाला [`Axis`](../axis/) प्राप्त करें। |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | आयाम की [`Unit`](../unit/) प्राप्त करें। |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | पता करता है कि यह SRS अन्य SRS के बराबर है या नहीं। |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | निर्धारित करें कि यह SRS मान्य है या नहीं। |

### साथ ही देखें

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


