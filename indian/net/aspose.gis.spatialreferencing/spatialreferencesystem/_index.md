---
title: "क्लास SpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystem क्लास। स्पैशियल रेफ़रेंस सिस्टम निर्देशांक को पृथ्वी पर स्थानों से जोड़ता है। SRS के विभिन्न प्रकार होते हैं, देखें Type। इसके अलावा, यदि SRS का प्रकार Geographic या Projected है, तो SRS संयुक्त या एकल हो सकता है, देखें IsCompound."
type: docs
weight: 4700
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

स्पैशियल रेफ़रेंस सिस्टम निर्देशांक को पृथ्वी पर स्थानों से जोड़ता है। SRS के विभिन्न प्रकार हैं, देखें [`Type`](./type/). इसके अलावा, यदि SRS का प्रकार Geographic या Projected है, तो SRS संयुक्त या एकल हो सकता है, देखें [`IsCompound`](./iscompound/).

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## गुण

| नाम | विवरण |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | इस SRS को [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) में परिवर्तित करता है। यदि रूपांतरण संभव है तो पता करने के लिए [`IsCompound`](./iscompound/) का उपयोग करें। |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | इस SRS को [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) में परिवर्तित करता है। यदि रूपांतरण संभव है तो पता करने के लिए [`Type`](./type/) का उपयोग करें। |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | इस SRS को [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) में परिवर्तित करता है। यदि रूपांतरण संभव है तो पता करने के लिए [`Type`](./type/) का उपयोग करें। |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | इस SRS को [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) में परिवर्तित करता है। यदि रूपांतरण संभव है तो पता करने के लिए [`Type`](./type/) का उपयोग करें। |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | इस SRS को [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) में परिवर्तित करता है। यदि रूपांतरण संभव है तो पता करने के लिए [`Type`](./type/) का उपयोग करें। |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | इस SRS को [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) में परिवर्तित करता है। यदि रूपांतरण संभव है तो पता करने के लिए [`Type`](./type/) का उपयोग करें। |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | इस SRS में आयामों की संख्या लौटाता है। |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | यदि इस वस्तु का पहचानकर्ता EPSG पहचानकर्ता है - उसका कोड लौटाएँ। अन्यथा -1 लौटाएँ। |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | इस SRS का भौगोलिक डेटम लौटाता है। |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | निर्धारित करता है कि इस SRS में भौगोलिक डेटम है या नहीं। यह प्रत्येक भौगोलिक, प्रोजेक्टेड और जियोसेंट्रिक SRS के लिए सत्य है। |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | लौटाता है कि इस SRS में प्रमुख मेरिडियन है या नहीं। यह प्रत्येक भौगोलिक, प्रोजेक्टेड और जियोसेंट्रिक SRS के लिए सत्य है। |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | इस पहचाने योग्य वस्तु का पहचानकर्ता। |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | यह बताता है कि यह SRS संयुक्त (दो SRS का संघ) है या नहीं। संयुक्त SRS में निम्नलिखित संयोजन मान्य माने जाते हैं: Geographic SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Geographic होगा। Projected SRS + Vertical SRS, इस स्थिति में संयुक्त SRS का प्रकार Projected होगा। यदि SRS के संयोजन भिन्न होते हैं, तो संयुक्त SRS का प्रकार Unknown होगा। |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | यह बताता है कि यह SRS एकल है (दो SRS का संघ नहीं)। |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | जैसा कि [`Validate`](./validate/), लेकिन त्रुटि संदेश वापस नहीं करता। |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | इस वस्तु का नाम। |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | इस SRS का प्राइम मेरिडियन लौटाता है। |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | इस SRS का प्रकार प्राप्त करता है, देखें [`SpatialReferenceSystemType`](../spatialreferencesystemtype/). |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) स्थानिक संदर्भ प्रणाली। |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS लैम्बर्ट एज़िमुथल इक्वल एरिया (EPSG:3035) स्थानिक संदर्भ प्रणाली। |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / लैम्बर्ट कॉन्फॉर्मल कोनिक (EPSG:3034) स्थानिक संदर्भ प्रणाली। |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) स्थानिक संदर्भ प्रणाली। |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) स्थानिक संदर्भ प्रणाली। |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / ब्रिटिश नेशनल ग्रिड (EPSG:27700) स्थानिक संदर्भ प्रणाली। |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | वेब मर्केटर (EPSG:3857) स्थानिक संदर्भ प्रणाली। |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) स्थानिक संदर्भ प्रणाली। |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) स्थानिक संदर्भ प्रणाली। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | निर्दिष्ट EPSG कोड के आधार पर एक स्थानिक संदर्भ प्रणाली बनाएं। |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | `SpatialReferenceSystem` को WKT (Well-Known Text) स्ट्रिंग के आधार पर नया बनाता है। |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | इस SRS का प्रतिनिधित्व WKT स्ट्रिंग के रूप में लौटाता है। परिणामस्वरूप WKT स्ट्रिंग OGC 01-009 विनिर्देशन से मेल खाएगी, आमतौर पर इसे "WKT1" कहा जाता है। |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | आयाम का वर्णन करने वाला [`Axis`](../axis/) प्राप्त करें। |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | आयाम की [`Unit`](../unit/) प्राप्त करें। |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | पता करता है कि यह SRS अन्य SRS के बराबर है या नहीं। |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है। |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | निर्धारित करें कि यह SRS मान्य है या नहीं। |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | संयुक्त SRS बनाएं। |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | कस्टम पैरामीटरों से जियोसेंट्रिक SRS बनाएं। |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | कस्टम पैरामीटरों से भौगोलिक SRS बनाएं। |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | स्थानीय स्थानिक संदर्भ प्रणाली बनाएं। |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | कस्टम पैरामीटरों से प्रोजेक्टेड SRS बनाएं। |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | वर्टिकल SRS बनाएं। |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | निर्धारित करता है कि दो SRS समान हैं या नहीं। समान SRS के समतुल्य निर्देशांक पृथ्वी पर एक ही स्थान से मेल खाते हैं। समतुल्य SRS के कुछ पैरामीटर अलग हो सकते हैं, उदाहरण के लिए [`Name`](../identifiableobject/name/). |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | निर्दिष्ट EPSG कोड के आधार पर एक स्थानिक संदर्भ प्रणाली बनाएं। |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | `SpatialReferenceSystem` को WKT (Well-Known Text) स्ट्रिंग के आधार पर नया बनाता है। |

### साथ ही देखें

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


