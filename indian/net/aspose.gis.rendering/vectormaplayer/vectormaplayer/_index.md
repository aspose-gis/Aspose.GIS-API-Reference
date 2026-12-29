---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorMapLayer कंस्ट्रक्टर। डिफ़ॉल्ट Symbolizer के साथ नया इंस्टेंस बनाता है"
type: docs
weight: 10
url: /hi/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

डिफ़ॉल्ट सिम्बोलाइज़र के साथ नया इंस्टेंस बनाता है।

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | विशेषताएँ अनुक्रम। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |

### साथ ही देखें

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

डिफ़ॉल्ट सिम्बोलाइज़र के साथ नया इंस्टेंस बनाता है।

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | विशेषताएँ अनुक्रम। |
| सिंबोलाइज़र | VectorSymbolizer | लेयर को रेंडर करने के लिए उपयोग करने वाला Symbolizer। यदि `null` हो, तो डिफ़ॉल्ट Symbolizer उपयोग किया जाएगा। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |

### साथ ही देखें

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

डिफ़ॉल्ट सिम्बोलाइज़र के साथ नया इंस्टेंस बनाता है।

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | विशेषताएँ अनुक्रम। |
| सिंबोलाइज़र | VectorSymbolizer | लेयर को रेंडर करने के लिए उपयोग करने वाला Symbolizer। यदि `null` हो, तो डिफ़ॉल्ट Symbolizer उपयोग किया जाएगा। |
| labeling | Labeling | लेयर में फीचर्स को लेबल करने के लिए उपयोग किया जाने वाला लेबलिंग। यदि `null` है, तो डिफ़ॉल्ट [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) उपयोग किया जाएगा। |
| defaultReferenceSystem | SpatialReferenceSystem | यदि स्रोत स्पैशियल रेफ़रेंस (layer\sequence) अनुपलब्ध है तो उसके लिए मान निर्दिष्ट करता है। डिफ़ॉल्ट **null** उपयोग किया जाएगा। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |

### साथ ही देखें

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

डिफ़ॉल्ट सिम्बोलाइज़र के साथ नया इंस्टेंस बनाता है।

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| लेयर | VectorLayer | वेक्टर लेयर। |
| keepOpen | Boolean | `true` लेयर को खुला रखने के लिए जब [`VectorMapLayer`](../) ऑब्जेक्ट डिस्पोज़ हो जाए; अन्यथा, `false`। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

नया इंस्टेंस बनाता है।

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| लेयर | VectorLayer | वेक्टर लेयर। |
| सिंबोलाइज़र | VectorSymbolizer | लेयर को रेंडर करने के लिए उपयोग करने वाला Symbolizer। यदि `null` हो, तो डिफ़ॉल्ट Symbolizer उपयोग किया जाएगा। |
| keepOpen | Boolean | `true` लेयर को खुला रखने के लिए जब [`VectorMapLayer`](../) ऑब्जेक्ट डिस्पोज़ हो जाए; अन्यथा, `false`। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

नया इंस्टेंस बनाता है।

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| लेयर | VectorLayer | वेक्टर लेयर। |
| सिंबोलाइज़र | VectorSymbolizer | लेयर को रेंडर करने के लिए उपयोग करने वाला Symbolizer। यदि `null` हो, तो डिफ़ॉल्ट Symbolizer उपयोग किया जाएगा। |
| labeling | Labeling | लेयर में फीचर्स को लेबल करने के लिए उपयोग किया जाने वाला लेबलिंग। यदि `null` है, तो डिफ़ॉल्ट [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) उपयोग किया जाएगा। |
| keepOpen | Boolean | `true` लेयर को खुला रखने के लिए जब [`VectorMapLayer`](../) ऑब्जेक्ट डिस्पोज़ हो जाए; अन्यथा, `false`। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

नया इंस्टेंस बनाता है।

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| लेयर | VectorLayer | वेक्टर लेयर। |
| सिंबोलाइज़र | VectorSymbolizer | लेयर को रेंडर करने के लिए उपयोग करने वाला Symbolizer। यदि `null` हो, तो डिफ़ॉल्ट Symbolizer उपयोग किया जाएगा। |
| labeling | Labeling | लेयर में फीचर्स को लेबल करने के लिए उपयोग किया जाने वाला लेबलिंग। यदि `null` है, तो डिफ़ॉल्ट [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) उपयोग किया जाएगा। |
| defaultReferenceSystem | SpatialReferenceSystem | यदि स्रोत स्पैशियल रेफ़रेंस (layer\sequence) अनुपलब्ध है तो उसके लिए मान निर्दिष्ट करता है। डिफ़ॉल्ट **null** उपयोग किया जाएगा। |
| keepOpen | Boolean | `true` लेयर को खुला रखने के लिए जब [`VectorMapLayer`](../) ऑब्जेक्ट डिस्पोज़ हो जाए; अन्यथा, `false`। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


