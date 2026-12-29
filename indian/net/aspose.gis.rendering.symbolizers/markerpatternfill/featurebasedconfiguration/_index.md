---
title: "MarkerPatternFill.FeatureBasedConfiguration"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "MarkerPatternFill प्रॉपर्टी। एक कॉलबैक जो फीचर को रेंडर करने से पहले इस सिम्बोलाइज़र को कॉन्फ़िगर करने के लिए उपयोग किया जाता है।"
type: docs
weight: 20
url: /hi/net/aspose.gis.rendering.symbolizers/markerpatternfill/featurebasedconfiguration/
---
## MarkerPatternFill.FeatureBasedConfiguration property

एक कॉलबैक जो इस प्रतीककर्ता को फीचर रेंडर करने से पहले कॉन्फ़िगर करने के लिए उपयोग किया जाता है।

```csharp
public Action<Feature, MarkerPatternFill> FeatureBasedConfiguration { get; set; }
```

## टिप्पणियाँ

यह कॉलबैक प्रत्येक फीचर को रेंडर करने से पहले बुलाया जाता है। यह एक फीचर को स्वीकार करता है जो रेंडर होने वाला है और इस सिम्बोलाइज़र की एक क्लोन। क्लोन की प्रॉपर्टीज़ को बदलकर, फीचर के एट्रिब्यूट्स के आधार पर सिम्बोलाइज़र के व्यवहार को अपडेट करना संभव है।

### साथ ही देखें

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerPatternFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markerpatternfill/)
* assembly [Aspose.GIS](../../../)


