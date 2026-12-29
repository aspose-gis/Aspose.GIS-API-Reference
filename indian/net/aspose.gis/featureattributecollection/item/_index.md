---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FeatureAttributeCollection प्रॉपर्टी। निर्दिष्ट सूचकांक पर FeatureAttribute को प्राप्त या सेट करता है"
type: docs
weight: 30
url: /hi/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

निर्दिष्ट अनुक्रमांक पर [`FeatureAttribute`](../../featureattribute/) को प्राप्त करता है या सेट करता है।

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| पैरामीटर | विवरण |
| --- | --- |
| index | प्राप्त करने या सेट करने के लिए विशेषता का शून्य-आधारित अनुक्रमांक। |

### रिटर्न वैल्यू

निर्दिष्ट अनुक्रमांक पर विशेषता।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | इंडेक्स सीमा से बाहर है। |
| InvalidOperationException | एक लॉक की गई संग्रह को संशोधित करने का प्रयास। |

### साथ ही देखें

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

निर्दिष्ट नाम के साथ [`FeatureAttribute`](../../featureattribute/) को प्राप्त करता है या सेट करता है।

```csharp
public FeatureAttribute this[string name] { get; }
```

| पैरामीटर | विवरण |
| --- | --- |
| नाम | विशेषताओं का नाम। |

### रिटर्न वैल्यू

निर्दिष्ट नाम वाली विशेषता, या यदि नहीं मिली तो `null`।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | विशेषता का नाम `null` है। |

### साथ ही देखें

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


