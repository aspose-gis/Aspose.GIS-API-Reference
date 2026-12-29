---
title: "क्लास LocalSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.LocalSpatialReferenceSystem क्लास। Local SRS कुछ वस्तु से जुड़े निर्देशांक होते हैं, पृथ्वी नहीं।"
type: docs
weight: 4630
url: /hi/net/aspose.gis.spatialreferencing/localspatialreferencesystem/
---
## LocalSpatialReferenceSystem class

स्थानीय SRS कुछ ऑब्जेक्ट से संबंधित निर्देशांक होते हैं, पृथ्वी नहीं।

```csharp
public class LocalSpatialReferenceSystem : SpatialReferenceSystem
```

## गुण

| नाम | विवरण |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | इस SRS को [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`IsCompound`](../spatialreferencesystem/iscompound/) का उपयोग करें। |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | इस SRS को [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | इस SRS को [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| override [AsLocal](../../aspose.gis.spatialreferencing/localspatialreferencesystem/aslocal/) { get; } | इसे लौटाएँ। |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | इस SRS को [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | इस SRS को [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) में परिवर्तित करके लौटाता है। यह जानने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/localspatialreferencesystem/dimensionscount/) { get; } | इस SRS में आयामों की संख्या। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/geographicdatum/) { get; } | InvalidOperationException फेंकता है, क्योंकि Local SRS में geographic datum नहीं है। |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasgeographicdatum/) { get; } | `false` लौटाता है, क्योंकि Local SRS में geographic datum नहीं है। |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasprimemeridian/) { get; } | `false` लौटाता है, क्योंकि Local SRS में प्राइम मेरिडियन नहीं है। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | यह बताता है कि यह SRS संयुक्त (दो SRS का संघ) है या नहीं। संयुक्त SRS में निम्नलिखित संयोजन मान्य माने जाते हैं: Geographic SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Geographic होगा। Projected SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Projected होगा। यदि SRS के संयोजन भिन्न होते हैं, तो संयुक्त SRS का प्रकार Unknown होगा। |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | यह बताता है कि यह SRS एकल है (दो SRS का संघ नहीं)। |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | `[`Validate`](../spatialreferencesystem/validate/)` के समान, लेकिन त्रुटि संदेश नहीं लौटाता। |
| [LocalDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/localdatum/) { get; } | Datum, जो मापन विधि का वर्णन करता है। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/primemeridian/) { get; } | InvalidOperationException फेंकता है, क्योंकि Local SRS में प्राइम मेरिडियन नहीं है। |
| override [Type](../../aspose.gis.spatialreferencing/localspatialreferencesystem/type/) { get; } | Local लौटाएँ। |
| [Unit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/unit/) { get; } | इस SRS की इकाई। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | इस SRS का प्रतिनिधित्व WKT स्ट्रिंग के रूप में लौटाता है। परिणामस्वरूप WKT स्ट्रिंग OGC 01-009 विनिर्देशन से मेल खाएगी, आमतौर पर इसे "WKT1" कहा जाता है। |
| override [GetAxis](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getaxis/)(int) | आयाम का वर्णन करने वाला [`Axis`](../axis/) प्राप्त करें। |
| override [GetUnit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getunit/)(int) | आयाम की [`Unit`](./unit/) प्राप्त करें। |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/localspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | पता करता है कि यह SRS अन्य SRS के बराबर है या नहीं। |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| override [Validate](../../aspose.gis.spatialreferencing/localspatialreferencesystem/validate/)(out string) | निर्धारित करें कि यह SRS वैध है या नहीं। वैधता विवरण के लिए [`Validate`](../spatialreferencesystem/validate/) देखें। |

### साथ ही देखें

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


