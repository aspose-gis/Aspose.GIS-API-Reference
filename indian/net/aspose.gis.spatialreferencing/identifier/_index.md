---
title: "क्लास Identifier"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.Identifier क्लास। एक पहचानकर्ता का प्रतिनिधित्व करता है जो वस्तु के बाहरी विवरण का संदर्भ है। यदि आप WKT से SRS बनाते हैं तो Identifier AUTHORITY कुंजीशब्द के अनुरूप होता है।"
type: docs
weight: 4610
url: /hi/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

एक पहचानकर्ता का प्रतिनिधित्व करता है - वस्तु के बाहरी विवरण का संदर्भ। यदि आप WKT से SRS बनाते हैं, तो `Identifier` "AUTHORITY" कुंजीशब्द के अनुरूप होता है।

```csharp
public class Identifier : IEquatable<Identifier>
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Identifier](identifier/)(string, string) | नई इंस्टेंस बनाएं। |

## गुण

| नाम | विवरण |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | एक प्राधिकरण का नाम, जिसने एक [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/) प्रदान किया। |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | एक अद्वितीय तरीका जिससे एक वस्तु को [`AuthorityName`](./authorityname/) के भीतर दर्शाया जाता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | एक नया Identifier बनाता है जो कोड *epsgCode* के साथ EPSG पहचानकर्ता को दर्शाता है। |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | संकेत करता है कि वर्तमान वस्तु समान प्रकार की किसी अन्य वस्तु के बराबर है या नहीं। |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | निर्धारित करता है कि निर्दिष्ट वस्तु वर्तमान वस्तु के बराबर है या नहीं। |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | यदि यह वस्तु एक मान्य EPSG पहचानकर्ता का प्रतिनिधित्व करती है (उदा. - प्राधिकरण नाम "EPSG" है और प्राधिकरण अद्वितीय पहचानकर्ता पूर्णांक है) - इसे लौटाएँ। अन्यथा -1 लौटाएँ। |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है। |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | ऑपरेटर == को लागू करता है। |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | ऑपरेटर != को लागू करता है। |

## उदाहरण

WGS 84 स्पैशियल रेफ़रेंस सिस्टम का EPSG कोड 4326 है, इसलिए इसमें पहचानकर्ता हो सकता है:

```csharp
new  {  = "EPSG",  = 4326 };
```

WGS 84 एलिप्सॉइड का EPSG कोड 7030 है, और इसमें पहचानकर्ता हो सकता है:

```csharp
new  {  = "EPSG",  = 7030 };
```

### साथ ही देखें

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


