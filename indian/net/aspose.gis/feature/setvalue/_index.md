---
title: "Feature.SetValue"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Feature मेथड। एट्रिब्यूट का नया मान सेट करता है।"
type: docs
weight: 100
url: /hi/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

किसी गुण का नया मान सेट करता है।

```csharp
public void SetValue<T>(string attributeName, T value)
```

| पैरामीटर | विवरण |
| --- | --- |
| T | मान का प्रकार। |
| attributeName | विशेषता का नाम। |
| मान | एट्रीब्यूट का मान। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | विशेषता का नाम `null` है। |
| ArgumentException | इस लेयर में इस नाम वाला एट्रिब्यूट मौजूद नहीं है। |
| InvalidOperationException | एट्रिब्यूट लॉक नहीं है। |
| InvalidCastException | मान का प्रकार IConvertible को लागू नहीं करता है। |
| FormatException | रूपांतरण विफल रहा क्योंकि मान गलत प्रारूप में है। |
| OverflowException | ओवरफ़्लो के कारण रूपांतरण विफल रहा। |

## टिप्पणियाँ

यह मेथड मान को स्वचालित रूप से एट्रीब्यूट के प्रकार में बदलता है।

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


