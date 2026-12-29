---
title: "क्लास Extent"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Extent क्लास। दो‑आयामी स्पैशियल बाउंडिंग बॉक्स"
type: docs
weight: 1610
url: /hi/net/aspose.gis/extent/
---
## Extent class

एक द्वि-आयामी स्थानिक बाउंडिंग बॉक्स।

```csharp
public class Extent : IEquatable<Extent>
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Extent](extent/#constructor)() | नया इंस्टेंस बनाता है। |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | नया इंस्टेंस बनाता है। |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | नया इंस्टेंस बनाता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Extent का केंद्र। |
| [Height](../../aspose.gis/extent/height/) { get; } | Extent की ऊँचाई। |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | निर्धारित करता है कि यह `Extent` वैध है या नहीं। |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) इस extent से जुड़ा हुआ है। यदि [`SpatialReferenceSystem`](./spatialreferencesystem/) अज्ञात है तो यह `null` हो सकता है। विभिन्न स्पैशियल रेफ़रेंस सिस्टम के बीच extent को ट्रांसफ़ॉर्म करने के लिए [`GetTransformed`](./gettransformed/) का उपयोग करें। |
| [Width](../../aspose.gis/extent/width/) { get; } | विस्तार की चौड़ाई। |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | X निर्देशांक का अधिकतम मान। |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | X निर्देशांक का न्यूनतम मान। |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Y निर्देशांक का अधिकतम मान। |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Y निर्देशांक का न्यूनतम मान। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | इस उदाहरण की प्रतिलिपि बनाता है। |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | निर्धारित करता है कि यह विस्तार तर्क को सम्मिलित करता है या नहीं। |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | निर्धारित करता है कि यह विस्तार तर्क को सम्मिलित करता है या नहीं। |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | निर्धारित करता है कि यह विस्तार तर्कों द्वारा परिभाषित एक निर्देशांक को सम्मिलित करता है या नहीं। |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | संकेत करता है कि वर्तमान वस्तु समान प्रकार की किसी अन्य वस्तु के बराबर है या नहीं। |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | निर्धारित करता है कि निर्दिष्ट वस्तु वर्तमान वस्तु के बराबर है या नहीं। |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है। |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | निर्दिष्ट [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) में नया विस्तार लौटाता है जो इस विस्तार को सम्मिलित करता है। |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | इस विस्तार को बढ़ाता है ताकि यह तर्क को सम्मिलित करे। |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | इस विस्तार को बढ़ाता है ताकि यह निर्दिष्ट बिंदु को सम्मिलित करे। |
| [GrowX](../../aspose.gis/extent/growx/)(double) | X अक्ष के साथ इस विस्तार को बढ़ाता है ताकि यह निर्दिष्ट मान को सम्मिलित करे। |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Y अक्ष के साथ इस विस्तार को बढ़ाता है ताकि यह निर्दिष्ट मान को सम्मिलित करे। |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | निर्धारित करता है कि यह विस्तार तर्क के साथ प्रतिच्छेद करता है या नहीं। |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | निर्धारित करता है कि यह विस्तार तर्क के साथ प्रतिच्छेद करता है या नहीं। |
| [Normalize](../../aspose.gis/extent/normalize/)() | यदि [`Width`](./width/) नकारात्मक है तो [`XMin`](./xmin/) को [`XMax`](./xmax/) के साथ बदलता है और यदि [`Height`](./height/) नकारात्मक है तो [`YMin`](./ymin/) को [`YMax`](./ymax/) के साथ बदलता है। |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | इस विस्तार को एक आयताकार बहुभुज में परिवर्तित करता है जो इसे दर्शाता है। |
| override [ToString](../../aspose.gis/extent/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [operator ==](../../aspose.gis/extent/op_equality/) | '==' ऑपरेटर को लागू करता है। |
| [operator !=](../../aspose.gis/extent/op_inequality/) | '!=' ऑपरेटर को लागू करता है। |

### साथ ही देखें

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


