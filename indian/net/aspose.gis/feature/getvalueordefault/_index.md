---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Feature मेथड। एट्रीब्यूट का मान प्राप्त करता है या यदि मान अनसेट या null है तो DefaultValue देता है"
type: docs
weight: 40
url: /hi/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

एट्रीब्यूट का मान प्राप्त करता है, या यदि मान अनसेट या `null` है तो [`DefaultValue`](../../featureattribute/defaultvalue/) देता है।

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

यह मेथड मान को स्वचालित रूप से जेनेरिक टाइप पैरामीटर में अनुरोधित प्रकार में बदलता है।

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

एट्रीब्यूट का मान प्राप्त करता है, या यदि मान अनसेट या `null` है तो [`DefaultValue`](../../featureattribute/defaultvalue/) देता है।

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| attributeName | String | विशेषता का नाम। |
| defaultValue | Object | यदि एट्रीब्यूट मान अनुपलब्ध है तो लौटाने के लिए मान। डिफ़ॉल्ट मान `null` है। |

### रिटर्न वैल्यू

एट्रीब्यूट का मान।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | विशेषता का नाम `null` है। |
| ArgumentException | इस लेयर में इस नाम वाला एट्रिब्यूट मौजूद नहीं है। |
| InvalidOperationException | एट्रिब्यूट लॉक नहीं है। |
| InvalidOperationException | इस फ़ीचर के लिए इस एट्रिब्यूट का मान सेट नहीं है। |

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

एट्रीब्यूट का मान प्राप्त करता है, या यदि मान अनसेट या `null` है तो [`DefaultValue`](../../featureattribute/defaultvalue/) देता है।

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| पैरामीटर | विवरण |
| --- | --- |
| T | मान के लिए इच्छित प्रकार। |
| attributeName | विशेषता का नाम। |
| defaultValue | यदि एट्रीब्यूट मान अनुपलब्ध है तो लौटाने के लिए मान। |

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

यह मेथड मान को स्वचालित रूप से जेनेरिक टाइप पैरामीटर में अनुरोधित प्रकार में बदलता है।

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


