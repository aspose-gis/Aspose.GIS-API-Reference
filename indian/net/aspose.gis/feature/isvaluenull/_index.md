---
title: "Feature.IsValueNull"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Feature मेथड। निर्धारित करता है कि निर्दिष्ट विशेषता को स्पष्ट रूप से null मान पर सेट किया गया है या नहीं।"
type: docs
weight: 80
url: /hi/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

निर्धारित करता है कि निर्दिष्ट गुण को स्पष्ट रूप से `null` मान पर सेट किया गया है या नहीं।

```csharp
public bool IsValueNull(string attributeName)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| attributeName | String | विशेषता का नाम। |

### रिटर्न वैल्यू

`true` यदि विशेषता का मान `null` है; अन्यथा `false`।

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


