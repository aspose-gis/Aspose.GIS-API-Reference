---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Feature मेथड। एट्रिब्यूट्स क्रम का मान सूची के रूप में प्राप्त करता है।"
type: docs
weight: 70
url: /hi/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

गुणों की अनुक्रमिक मानों को सूची के रूप में प्राप्त करता है।

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| पैरामीटर | विवरण |
| --- | --- |
| T | मानों के लिए इच्छित प्रकार। |
| attributeName | विशेषता का नाम। |
| separator | एक स्ट्रिंग जिसका उपयोग एट्रिब्यूट नाम और क्रम के इंडेक्स मान को अलग करने के लिए किया जाता है। |
| count | वापस करने के लिए मानों की गिनती (छूटे हुए मान को null से भरें)। |

### रिटर्न वैल्यू

एट्रिब्यूट्स के मानों की सूची जिनके नाम क्रम के इंडेक्स मान के अनुसार अलग होते हैं।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | विशेषता का नाम `null` है। |
| ArgumentException | इस लेयर में इस नाम वाला एट्रिब्यूट मौजूद नहीं है। |
| InvalidOperationException | एट्रिब्यूट लॉक नहीं है। |
| InvalidOperationException | इस फ़ीचर के लिए इस एट्रिब्यूट का मान सेट नहीं है। |
| InvalidCastException | अनुरोधित प्रकार IConvertible को लागू नहीं करता है। |
| InvalidCastException | एट्रिब्यूट का मान `null` है, लेकिन अनुरोधित प्रकार एक वैल्यू टाइप है। |
| FormatException | रूपांतरण विफल रहा क्योंकि मान गलत प्रारूप में है। |
| OverflowException | ओवरफ़्लो के कारण रूपांतरण विफल रहा। |

## टिप्पणियाँ

यह एकल मान प्राप्त करने के लिए [`GetValue`](../getvalue/) का उपयोग करता है। इसलिए, यह मेथड मान को स्वचालित रूप से जेनेरिक टाइप पैरामीटर में अनुरोधित प्रकार में परिवर्तित करता है। यदि इंडेक्स 0 वाला एट्रिब्यूट नहीं मिला तो यह ArgumentException उत्पन्न करेगा।

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


