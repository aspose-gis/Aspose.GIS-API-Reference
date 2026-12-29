---
title: "क्लास फीचर"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Feature क्लास। एक भौगोलिक फीचर जो ज्यामिति और उपयोगकर्ता-परिभाषित गुणों से बना है।"
type: docs
weight: 1620
url: /hi/net/aspose.gis/feature/
---
## Feature class

एक भौगोलिक फीचर जो ज्यामिति और उपयोगकर्ता-परिभाषित गुणों से बना है।

```csharp
public class Feature
```

## गुण

| नाम | विवरण |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | फीचर की ज्यामिति प्राप्त करता है या सेट करता है। `null` नहीं हो सकता, अनुपलब्ध ज्यामिति दर्शाने के लिए [`Null`](../../aspose.gis.geometries/geometry/null/) का उपयोग करें। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | दूसरे फीचर से गुणों के मानों की प्रतिलिपि बनाता है। |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | किसी गुण का मान प्राप्त करता है। |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | किसी गुण का मान प्राप्त करता है। |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | किसी गुण का मान प्राप्त करता है, या यदि मान सेट नहीं है या `null` है तो [`DefaultValue`](../featureattribute/defaultvalue/) का उपयोग करता है। |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | किसी गुण का मान प्राप्त करता है, या यदि मान सेट नहीं है या `null` है तो [`DefaultValue`](../featureattribute/defaultvalue/) का उपयोग करता है। |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | किसी गुण का मान प्राप्त करता है, या यदि मान सेट नहीं है या `null` है तो [`DefaultValue`](../featureattribute/defaultvalue/) का उपयोग करता है। |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | सभी गुणों के मानों को एक ऐरे में लौटाता है। |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | सभी गुणों के मानों को एक ऐरे में लौटाता है। अतिरिक्त मेमोरी आवंटन से बचने के लिए [`GetValues`](./getvalues/) मेथड का उपयोग करने पर विचार करें। |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | गुणों की अनुक्रमिक मानों को सूची के रूप में प्राप्त करता है। |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | निर्धारित करता है कि निर्दिष्ट गुण को स्पष्ट रूप से `null` मान पर सेट किया गया है या नहीं। |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | जाँचता है कि इस फीचर में गुण का मान सेट है या नहीं। |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | किसी गुण का नया मान सेट करता है। |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | गुण का मान `null` पर सेट करता है। |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | सभी गुणों के लिए नए मान सेट करता है। एक ही कॉल में मान सेट करने को सरल बनाने के लिए [`CopyValues`](./copyvalues/) मेथड का उपयोग करने पर भी विचार करें। |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | इस फीचर से गुण का मान हटाता है। |

### साथ ही देखें

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


