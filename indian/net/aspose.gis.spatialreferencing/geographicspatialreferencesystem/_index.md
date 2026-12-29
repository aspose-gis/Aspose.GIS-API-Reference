---
title: "क्लास GeographicSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem class. एक Geographic SRS वह SRS है जो अक्षांश और देशांतर पर आधारित है। एक Geographic SRS दो आयामी या तीन आयामी हो सकता है। यदि Geographic SRS तीन आयामी है तो यह वास्तव में दो आयामी SRS और लंबवत SRS का संयुक्त SRS होता है।"
type: docs
weight: 4580
url: /hi/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

एक भौगोलिक SRS वह SRS है जो लंबाई और अक्षांश पर आधारित है। एक भौगोलिक SRS दो-आयामी या तीन-आयामी हो सकता है। यदि भौगोलिक SRS तीन-आयामी है, तो यह वास्तव में दो-आयामी SRS और वर्टिकल SRS का एक कम्पाउंड SRS होता है।

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## गुण

| नाम | विवरण |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Unit, इस SRS में कोणीय आयामों के लिए उपयोग किया जाता है। |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | इस SRS को [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`IsCompound`](../spatialreferencesystem/iscompound/) का उपयोग करें। |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | इस SRS को [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | इसको लौटाता है। |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | इस SRS को [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | इस SRS को [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | इस SRS को [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) में परिवर्तित करके लौटाता है। यह जानने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | इस SRS में अक्षों का क्रम। यदि यह SRS मान्य नहीं है और अक्षों की दिशा गलत है, तो Invalid लौटाया जाता है। |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | इस SRS में आयामों की गिनती लौटाता है। Geographic SRS के लिए यह हो सकता है: दो - यदि यह एकल Geographic SRS है। तीन - यदि यह संयुक्त SRS है, जिसमें एकल दो आयामी Geographic SRS और लंबवत SRS शामिल हैं, जो तीसरा आयाम जोड़ता है। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | इस SRS का भौगोलिक डेटम लौटाता है। |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | `true` लौटाता है, क्योंकि Geographic SRS हमेशा प्राइम मेरिडियन रखता है। |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | `true` लौटाता है, क्योंकि Geographic SRS हमेशा प्राइम मेरिडियन रखता है। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | यह बताता है कि यह SRS संयुक्त (दो SRS का संघ) है या नहीं। संयुक्त SRS में निम्नलिखित संयोजन मान्य माने जाते हैं: Geographic SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Geographic होगा। Projected SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Projected होगा। यदि SRS के संयोजन भिन्न होते हैं, तो संयुक्त SRS का प्रकार Unknown होगा। |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | यह बताता है कि यह SRS एकल है (दो SRS का संघ नहीं)। |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | `[`Validate`](../spatialreferencesystem/validate/)` के समान, लेकिन त्रुटि संदेश नहीं लौटाता। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | इस SRS का प्राइम मेरिडियन लौटाता है। |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Geographic को लौटाता है। |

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


