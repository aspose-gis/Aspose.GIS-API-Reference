---
title: "क्लास PrecisionModel"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.PrecisionModel क्लास। PrecisionModel एक निर्देशांक में महत्वपूर्ण अंकों की संख्या निर्दिष्ट करता है।"
type: docs
weight: 3700
url: /hi/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` एक निर्देशांक में महत्वपूर्ण अंकों की संख्या निर्दिष्ट करता है।

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## गुण

| नाम | विवरण |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | एक सटीक प्रिसीजन मॉडल लौटाता है। सटीक प्रिसीजन मॉडल के अनुसार डबल मान के सभी अंक महत्वपूर्ण होते हैं। |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह प्रिसीजन मॉडल सटीक है या नहीं। |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह प्रिसीजन मॉडल राउंडिंग है या नहीं। |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | यदि यह राउंडिंग है तो प्रिसीजन मॉडल में महत्वपूर्ण अंकों की संख्या प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | एक राउंडिंग प्रिसीजन मॉडल लौटाता है। राउंडिंग प्रिसीजन मॉडल के अनुसार केवल सीमित संख्या में अंक महत्वपूर्ण होते हैं। |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | संकेत करता है कि वर्तमान वस्तु समान प्रकार की किसी अन्य वस्तु के बराबर है या नहीं। |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | संकेत करता है कि वर्तमान वस्तु समान प्रकार की किसी अन्य वस्तु के बराबर है या नहीं। |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है। |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | ऑपरेटर == को लागू करता है। |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | ऑपरेटर != को लागू करता है। |

## टिप्पणियाँ

PrecisionModel के दो प्रकार होते हैं: सटीक `PrecisionModel` (सभी अंक महत्वपूर्ण हैं); राउंडेड `PrecisionModel` (कुछ अंकों की संख्या महत्वपूर्ण है)। एक `PrecisionModel` को [`VectorLayer`](../vectorlayer/) पर [`DriverOptions`](../driveroptions/) के माध्यम से सेट किया जा सकता है ताकि ज्यामितियों को लिखते या पढ़ते समय निर्देशांक को राउंड किया जा सके।

### साथ ही देखें

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


