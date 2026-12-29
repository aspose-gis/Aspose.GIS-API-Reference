---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SimpleLabeling प्रॉपर्टी। एक कॉलबैक जो फीचर को हैंडल करने से पहले इस लेबलिंग को कॉन्फ़िगर करने के लिए उपयोग किया जाता है"
type: docs
weight: 20
url: /hi/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

एक कॉलबैक जो फीचर को संभालने से पहले इस लेबलिंग को कॉन्फ़िगर करने के लिए उपयोग किया जाता है।

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## टिप्पणियाँ

यह कॉलबैक प्रत्येक फीचर को लेबल करने से पहले बुलाया जाता है। यह एक फीचर को स्वीकार करता है जिसे लेबल किया जाना है और इस लेबलिंग की एक क्लोन। क्लोन की प्रॉपर्टीज़ बदलकर, फीचर के एट्रिब्यूट्स के आधार पर लेबलिंग के व्यवहार को अपडेट करना संभव है।

### साथ ही देखें

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


