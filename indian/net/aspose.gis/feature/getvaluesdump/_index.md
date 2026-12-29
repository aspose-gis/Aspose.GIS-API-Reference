---
title: "Feature.GetValuesDump"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Feature मेथड। सभी एट्रिब्यूट्स के मानों को एक एरे में लौटाता है। अतिरिक्त मेमोरी आवंटन से बचने के लिए GetValues मेथड का उपयोग करने पर विचार करें।"
type: docs
weight: 60
url: /hi/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

सभी एट्रिब्यूट्स के मानों को एक एरे में लौटाता है। अतिरिक्त मेमोरी आवंटन से बचने के लिए [`GetValues`](../getvalues/) मेथड का उपयोग करने पर विचार करें।

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| defaultValue | Object | यदि एट्रिब्यूट मान अनुपलब्ध (अनसेट) है तो लौटाने वाला मान। डिफ़ॉल्ट मान `null` है। 'unset' और '`null`' मानों को अलग करने के लिए 'DBNull.Value' का उपयोग करने पर विचार करें। |

### रिटर्न वैल्यू

एक नया एरे जिसमें एट्रिब्यूट मानों को कॉपी किया जाएगा।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| InvalidOperationException | एट्रिब्यूट लॉक नहीं है। |

## टिप्पणियाँ

फ़ीचर के मान एट्रिब्यूट्स को उस मान एरे में कॉपी किया जाता है जो पैरामीटर के रूप में पास किया गया है। जिन एट्रिब्यूट्स का मान सेट नहीं है, उनके लिए निर्दिष्ट 'unsetValue' पैरामीटर लौटाया जाता है।

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


