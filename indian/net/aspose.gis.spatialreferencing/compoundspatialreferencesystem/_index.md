---
title: "क्लास CompoundSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem क्लास। कॉम्पाउंड SRS दो अंतर्निहित SRS को जोड़ता है जिनमें से कोई भी कॉम्पाउंड नहीं हो सकता।"
type: docs
weight: 4510
url: /hi/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

कम्पाउंड SRS दो अंतर्निहित SRS को जोड़ता है, जिनमें से कोई भी कम्पाउंड नहीं हो सकता।

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## गुण

| नाम | विवरण |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | इसे लौटाएँ। |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | इस SRS को [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) में परिवर्तित करके लौटाता है। यदि परिवर्तन संभव है तो पता करने के लिए [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | इस SRS का भौगोलिक प्रतिनिधित्व लौटाएँ। यदि यह कॉम्पाउंड SRS वास्तव में एक भौगोलिक SRS का प्रतिनिधित्व करता है, तो परिणाम त्रि-आयामी भौगोलिक SRS होगा (देशांतर, अक्षांश, ऊँचाई आयामों के साथ)। अन्यथा एक अपवाद फेंका जाएगा। |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | इस SRS को [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) में परिवर्तित करता है। यह पता लगाने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | इस SRS का प्रोजेक्टेड प्रतिनिधित्व लौटाएँ। यदि यह कॉम्पाउंड SRS वास्तव में एक प्रोजेक्टेड SRS का प्रतिनिधित्व करता है, तो परिणाम त्रि-आयामी प्रोजेक्टेड SRS होगा (X, Y, ऊँचाई आयामों के साथ)। अन्यथा एक अपवाद फेंका जाएगा। |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | इस SRS को [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) में परिवर्तित करके लौटाता है। यह जानने के लिए कि परिवर्तन संभव है या नहीं, [`Type`](../spatialreferencesystem/type/) का उपयोग करें। |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | आयामों की संख्या। कॉम्पाउंड SRS के लिए यह अंतर्निहित SRS के आयामों की संख्या का योग है। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | इस SRS का भौगोलिक डेटम लौटाएँ। यदि दोनों [`Head`](./head/) और [`Tail`](./tail/) के पास भौगोलिक डेटम है - तो हेड का भौगोलिक डेटम लौटाएँ। |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | कॉम्पाउंड SRS के पास भौगोलिक डेटम होता है यदि किसी भी अंतर्निहित SRS के पास भौगोलिक डेटम हो। |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | कॉम्पाउंड SRS के पास प्राइम मेरिडियन होता है यदि किसी भी अंतर्निहित SRS के पास प्राइम मेरिडियन हो। |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | पहला अंतर्निहित SRS। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | `true` लौटाता है। |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | यह बताता है कि यह SRS एकल है (दो SRS का संघ नहीं)। |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | `[`Validate`](../spatialreferencesystem/validate/)` के समान, लेकिन त्रुटि संदेश नहीं लौटाता। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | इस SRS का प्राइम मेरिडियन लौटाएँ। यदि दोनों [`Head`](./head/) और [`Tail`](./tail/) के पास प्राइम मेरिडियन है - तो हेड का प्राइम मेरिडियन लौटाएँ। |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | दूसरा अंतर्निहित SRS। |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | इस कॉम्पाउंड SRS का प्रकार। यदि यह कॉम्पाउंड SRS भौगोलिक और वर्टिकल SRS का संयोजन है तो यह Geographic हो सकता है, या यदि यह प्रोजेक्टेड और वर्टिकल SRS का संयोजन है तो यह Projected हो सकता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | इस SRS का प्रतिनिधित्व WKT स्ट्रिंग के रूप में लौटाता है। परिणामस्वरूप WKT स्ट्रिंग OGC 01-009 विनिर्देशन से मेल खाएगी, आमतौर पर इसे "WKT1" कहा जाता है। |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | आयाम का वर्णन करने वाला [`Axis`](../axis/) प्राप्त करें। |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | आयाम की [`Unit`](../unit/) प्राप्त करें। |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | पता करता है कि यह SRS अन्य SRS के बराबर है या नहीं। |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | निर्धारित करें कि यह SRS वैध है या नहीं। वैधता विवरण के लिए [`Validate`](../spatialreferencesystem/validate/) देखें। |

### साथ ही देखें

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


