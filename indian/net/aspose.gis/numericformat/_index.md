---
title: "क्लास NumericFormat"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.NumericFormat class. NumericFormat का उपयोग पाठ में सामान्य संख्यात्मक प्रकारों को स्वरूपित करने के लिए किया जाता है"
type: docs
weight: 3440
url: /hi/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` का उपयोग पाठ में सामान्य संख्यात्मक प्रकारों को स्वरूपित करने के लिए किया जाता है।

```csharp
public abstract class NumericFormat
```

## गुण

| नाम | विवरण |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | एक संख्यात्मक मान को स्ट्रिंग में परिवर्तित करने के बाद उसे फिर से उसी संख्यात्मक मान में पार्स किया जा सके, यह सुनिश्चित करने के लिए परिवर्तित करता है और प्रयास करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | एक संख्या को वैज्ञानिक संकेतन के बिना स्थिर-बिंदु पाठ में परिवर्तित करता है। |
| static [General](../../aspose.gis/numericformat/general/)(int) | संख्या को उसके प्रकार और सटीकता संकेतक की उपस्थिति के आधार पर स्थिर-बिंदु या वैज्ञानिक संकेतन में से अधिक संक्षिप्त रूप में परिवर्तित करता है। उपयोग करने की अनुशंसा की जाती है। |

## टिप्पणियाँ

`NumericFormat` के तीन प्रकार हैं: General - स्थिर-बिंदु या वैज्ञानिक संकेतन। कुछ अंकों का महत्व है। RoundTrip - स्थिर-बिंदु या वैज्ञानिक संकेतन। अधिकतम अंकों का महत्व है। Flat - स्थिर-बिंदु संकेतन। कुछ अंकों का महत्व है।  एक `NumericFormat` को [`IGeometry`](../../aspose.gis.geometries/igeometry/) पर [`AsText`](../../aspose.gis.geometries/igeometry/astext/) के माध्यम से सेट किया जा सकता है ताकि ज्यामिति को उसके Well-Known Text (WKT) प्रतिनिधित्व में परिवर्तित करते समय संख्यात्मक स्वरूप निर्दिष्ट किया जा सके।

### साथ ही देखें

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


