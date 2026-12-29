---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FeatureAttribute प्रॉपर्टी। एट्रिब्यूट के लिए वह मान प्राप्त करता है या सेट करता है जो अनुपलब्ध डेटा को दर्शाता है"
type: docs
weight: 50
url: /hi/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

विशेषता के लिए वह मान प्राप्त करता है या सेट करता है, जो अनुपलब्ध डेटा को दर्शाता है।

```csharp
public object DefaultValue { get; set; }
```

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | विशेषता लॉक की गई है। |
| InvalidOperationException | यह एट्रिब्यूट `null` मानों की अनुमति नहीं देता है। |

## टिप्पणियाँ

यह वह मान है जो जानकारी के गायब हिस्से का प्रतिनिधित्व करता है, जब कोई एट्रिब्यूट `null` मान की अनुमति नहीं देता है। उन एट्रिब्यूट्स के लिए जो `null` मानों की अनुमति देते हैं ([`CanBeNull`](../canbenull/) == `true`), `DefaultValue` `null` रहता है जब तक कि स्पष्ट रूप से बदला न जाए।

### साथ ही देखें

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


