---
title: "Feature.GetValue"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Feature मेथड। एक विशेषता का मान प्राप्त करता है"
type: docs
weight: 30
url: /hi/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

किसी गुण का मान प्राप्त करता है।

```csharp
public object GetValue(string attributeName)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| attributeName | String | विशेषता का नाम। |

### रिटर्न वैल्यू

एट्रीब्यूट का मान।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | विशेषता का नाम `null` है। |
| ArgumentException | इस लेयर में इस नाम वाला एट्रिब्यूट मौजूद नहीं है। |
| InvalidOperationException | एट्रिब्यूट लॉक नहीं है। |
| InvalidOperationException | इस फ़ीचर के लिए इस एट्रिब्यूट का मान सेट नहीं है। |

## टिप्पणियाँ

यदि लेयर अपने फीचर्स को लेयर के लिए परिभाषित सभी विशेषताओं के मान रखने की आवश्यकता नहीं रखती है, तो जब कोई अनुपलब्ध मान अनुरोधित किया जाता है तो यह मेथड InvalidOperationException के साथ विफल हो सकता है। ऐसे लेयर्स के साथ काम करते समय, [`GetValueOrDefault`](../getvalueordefault/) का उपयोग करने पर विचार करें।

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

किसी गुण का मान प्राप्त करता है।

```csharp
public T GetValue<T>(string attributeName)
```

| पैरामीटर | विवरण |
| --- | --- |
| T | मान के लिए इच्छित प्रकार। |
| attributeName | विशेषता का नाम। |

### रिटर्न वैल्यू

एट्रीब्यूट का मान।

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

यह मेथड मान को स्वचालित रूप से जेनेरिक टाइप पैरामीटर में अनुरोधित प्रकार में परिवर्तित करता है। यदि लेयर अपने फीचर्स को लेयर के लिए परिभाषित सभी विशेषताओं के मान रखने की आवश्यकता नहीं रखती है, तो जब कोई अनुपलब्ध मान अनुरोधित किया जाता है तो यह मेथड InvalidOperationException के साथ विफल हो सकता है। ऐसे लेयर्स के साथ काम करते समय, [`GetValueOrDefault`](../getvalueordefault/) का उपयोग करने पर विचार करें।

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


