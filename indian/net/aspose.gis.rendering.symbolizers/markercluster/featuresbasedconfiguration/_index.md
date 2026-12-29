---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "MarkerCluster प्रॉपर्टी। एक कॉलबैक जो क्लस्टर सेंटर को रेंडर करने से पहले इस सिम्बोलाइज़र को कॉन्फ़िगर करने के लिए उपयोग किया जाता है।"
type: docs
weight: 20
url: /hi/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

एक कॉलबैक जिसका उपयोग क्लस्टर केंद्र को रेंडर करने से पहले इस सिम्बोलाइज़र को कॉन्फ़िगर करने के लिए किया जाता है।

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## टिप्पणियाँ

यह कॉलबैक हर क्लस्टर सेंटर को रेंडर करने से पहले बुलाया जाता है। यह उन फीचर्स को स्वीकार करता है जो रेंडर होने वाले हैं और इस सिम्बोलाइज़र की एक क्लोन। क्लोन की प्रॉपर्टीज़ बदलकर, फीचर्स के एट्रिब्यूट्स के आधार पर सिम्बोलाइज़र के व्यवहार को अपडेट करना संभव है।

### साथ ही देखें

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)


