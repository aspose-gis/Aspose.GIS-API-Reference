---
title: "Feature.IsValueSet"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Feature मेथड। जांचता है कि इस फीचर में विशेषता का मान सेट है या नहीं।"
type: docs
weight: 90
url: /hi/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

जाँचता है कि इस फीचर में गुण का मान सेट है या नहीं।

```csharp
public bool IsValueSet(string attributeName)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| attributeName | String | विशेषता का नाम। |

### रिटर्न वैल्यू

`true` यदि निर्दिष्ट विशेषता का मान सेट है; अन्यथा `false`।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | एट्रिब्यूट लॉक नहीं है। |
| ArgumentException | इस लेयर में इस नाम वाला एट्रिब्यूट मौजूद नहीं है। |
| ArgumentNullException | विशेषता का नाम `null` है। |

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


