---
title: "क्लास VerticalSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.VerticalSpatialReferenceSystem क्लास। वर्टिकल SRS एक आयामी SRS है जो ऊँचाई निर्देशांक को वर्णित करता है।"
type: docs
weight: 4760
url: /hi/net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/
---
## VerticalSpatialReferenceSystem class

Vertical SRS एक आयामी SRS है जो ऊँचाई निर्देशांक का वर्णन करता है।

```csharp
public class VerticalSpatialReferenceSystem : SpatialReferenceSystem
```

## गुण

| नाम | विवरण |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | इस SRS को [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`IsCompound`](../spatialreferencesystem/iscompound/) का उपयोग करें। |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | इस SRS को [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | इस SRS को [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | इस SRS को [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | इस SRS को [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| override [AsVertical](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/asvertical/) { get; } | इस SRS को लौटाता है। |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/dimensionscount/) { get; } | 1 लौटाता है, क्योंकि ऊर्ध्वाधर SRS हमेशा एक-आयामी होता है। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/geographicdatum/) { get; } | InvalidOperationException फेंकता है, क्योंकि ऊर्ध्वाधर SRS में भौगोलिक डेटम नहीं है। |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasgeographicdatum/) { get; } | `false` लौटाता है, क्योंकि ऊर्ध्वाधर SRS में भौगोलिक डेटम नहीं है। |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasprimemeridian/) { get; } | `false` लौटाता है, क्योंकि ऊर्ध्वाधर SRS में प्राइम मेरिडियन नहीं है। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | यह बताता है कि यह SRS संयुक्त (दो SRS का संघ) है या नहीं। संयुक्त SRS में निम्नलिखित संयोजन मान्य माने जाते हैं: Geographic SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Geographic होगा। Projected SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Projected होगा। यदि SRS के संयोजन भिन्न होते हैं, तो संयुक्त SRS का प्रकार Unknown होगा। |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | यह बताता है कि यह SRS एकल है (दो SRS का संघ नहीं)। |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | `[`Validate`](../spatialreferencesystem/validate/)` के समान, लेकिन त्रुटि संदेश नहीं लौटाता। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/primemeridian/) { get; } | InvalidOperationException फेंकता है, क्योंकि ऊर्ध्वाधर SRS में प्राइम मेरिडियन नहीं है। |
| override [Type](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/type/) { get; } | Vertical लौटाता है। |
| [VerticalDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticaldatum/) { get; } | इस SRS में उपयोग किया गया डेटम। |
| [VerticalUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticalunit/) { get; } | इस SRS में उपयोग किया गया इकाई। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | इस SRS का प्रतिनिधित्व WKT स्ट्रिंग के रूप में लौटाता है। परिणामस्वरूप WKT स्ट्रिंग OGC 01-009 विनिर्देशन से मेल खाएगी, आमतौर पर इसे "WKT1" कहा जाता है। |
| override [GetAxis](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getaxis/)(int) | आयाम का वर्णन करने वाला [`Axis`](../axis/) प्राप्त करें। |
| override [GetUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getunit/)(int) | आयाम की [`Unit`](../unit/) प्राप्त करें। |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | पता करता है कि यह SRS अन्य SRS के बराबर है या नहीं। |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| override [Validate](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/validate/)(out string) | निर्धारित करें कि यह SRS वैध है या नहीं। वैधता विवरण के लिए [`Validate`](../spatialreferencesystem/validate/) देखें। |

### साथ ही देखें

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


