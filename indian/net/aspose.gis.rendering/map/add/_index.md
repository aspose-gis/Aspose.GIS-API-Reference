---
title: "Map.Add"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Map मेथड। डिफ़ॉल्ट सिम्बोलाइज़र के साथ एक VectorMapLayer बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।"
type: docs
weight: 110
url: /hi/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

डिफ़ॉल्ट सिम्बोलाइज़र के साथ एक [`VectorMapLayer`](../../vectormaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| layer | VectorLayer | एक वेक्टर लेयर जिसे [`VectorMapLayer`](../../vectormaplayer/) द्वारा दर्शाया जाता है। |
| keepOpen | Boolean | `true` ताकि वेक्टर लेयर को [`Map`](../) ऑब्जेक्ट नष्ट होने के बाद खुला रखा जाए; `false` लेयर को नष्ट करने के लिए। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

एक [`VectorMapLayer`](../../vectormaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| layer | VectorLayer | एक वेक्टर लेयर जिसे [`VectorMapLayer`](../../vectormaplayer/) द्वारा दर्शाया जाता है। |
| सिंबोलाइज़र | VectorSymbolizer | रेंडरिंग के लिए उपयोग करने वाला सिंबोलाइज़र। यदि `null` है, तो डिफ़ॉल्ट सिंबोलाइज़र उपयोग किया जाता है। |
| keepOpen | Boolean | `true` ताकि वेक्टर लेयर को [`Map`](../) ऑब्जेक्ट नष्ट होने के बाद खुला रखा जाए; `false` लेयर को नष्ट करने के लिए। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

एक [`VectorMapLayer`](../../vectormaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| layer | VectorLayer | एक वेक्टर लेयर जिसे [`VectorMapLayer`](../../vectormaplayer/) द्वारा दर्शाया जाता है। |
| सिंबोलाइज़र | VectorSymbolizer | रेंडरिंग के लिए उपयोग करने वाला सिंबोलाइज़र। यदि `null` है, तो डिफ़ॉल्ट सिंबोलाइज़र उपयोग किया जाता है। |
| labeling | Labeling | लेयर में फीचर्स को लेबल करने के लिए उपयोग किया जाने वाला लेबलिंग। यदि `null` है, तो डिफ़ॉल्ट [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) उपयोग किया जाएगा। |
| keepOpen | Boolean | `true` ताकि लेयर को [`Map`](../) ऑब्जेक्ट नष्ट होने के बाद खुला रखा जाए; अन्यथा, `false`। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

एक [`VectorMapLayer`](../../vectormaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| layer | VectorLayer | एक वेक्टर लेयर जिसे [`VectorMapLayer`](../../vectormaplayer/) द्वारा दर्शाया जाता है। |
| सिंबोलाइज़र | VectorSymbolizer | रेंडरिंग के लिए उपयोग करने वाला सिंबोलाइज़र। यदि `null` है, तो डिफ़ॉल्ट सिंबोलाइज़र उपयोग किया जाता है। |
| labeling | Labeling | लेयर में फीचर्स को लेबल करने के लिए उपयोग किया जाने वाला लेबलिंग। यदि `null` है, तो डिफ़ॉल्ट [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) उपयोग किया जाएगा। |
| defaultReferenceSystem | SpatialReferenceSystem | यदि स्रोत स्पैशियल रेफ़रेंस (layer\sequence) अनुपलब्ध है तो उसके लिए मान निर्दिष्ट करता है। डिफ़ॉल्ट **null** उपयोग किया जाएगा। |
| keepOpen | Boolean | `true` ताकि लेयर को [`Map`](../) ऑब्जेक्ट नष्ट होने के बाद खुला रखा जाए; अन्यथा, `false`। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

एक [`VectorMapLayer`](../../vectormaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | एक फीचर अनुक्रम जिसे [`VectorMapLayer`](../../vectormaplayer/) द्वारा दर्शाया जाता है। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | फीचर अनुक्रम `null` है। |

### साथ ही देखें

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

एक [`VectorMapLayer`](../../vectormaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | एक फीचर अनुक्रम जिसे [`VectorMapLayer`](../../vectormaplayer/) द्वारा दर्शाया जाता है। |
| सिंबोलाइज़र | VectorSymbolizer | रेंडरिंग के लिए उपयोग करने वाला सिंबोलाइज़र। यदि `null` है, तो डिफ़ॉल्ट सिंबोलाइज़र उपयोग किया जाता है। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | फीचर अनुक्रम `null` है। |

### साथ ही देखें

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

एक [`VectorMapLayer`](../../vectormaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | एक फीचर अनुक्रम जिसे [`VectorMapLayer`](../../vectormaplayer/) द्वारा दर्शाया जाता है। |
| सिंबोलाइज़र | VectorSymbolizer | रेंडरिंग के लिए उपयोग किया जाने वाला सिम्बोलाइज़र। |
| labeling | Labeling | लेयर में फीचर्स को लेबल करने के लिए उपयोग किया जाने वाला लेबलिंग। यदि `null` है, तो [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) उपयोग किया जाएगा। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | फीचर अनुक्रम `null` है। |

### साथ ही देखें

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

मानचित्र में एक लेयर जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है।

```csharp
public void Add(MapLayer mapLayer)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| mapLayer | MapLayer | जोड़ने के लिए लेयर। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |

### साथ ही देखें

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

डिफ़ॉल्ट कलराइज़र के साथ एक [`RasterMapLayer`](../../rastermaplayer/) बनाता है और इसे मानचित्र में जोड़ता है।

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| layer | RasterLayer | एक वेक्टर लेयर जिसे [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) द्वारा दर्शाया जाता है। |
| colorizer | RasterColorizer | रेंडरिंग के लिए उपयोग किया जाने वाला कलराइज़र। यदि `null` है, तो डिफ़ॉल्ट कलराइज़र उपयोग किया जाता है। |
| keepOpen | Boolean | `true` ताकि रास्टर लेयर को [`Map`](../) ऑब्जेक्ट नष्ट होने के बाद खुला रखा जाए; `false` लेयर को नष्ट करने के लिए। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | लेयर `null` है। |

### साथ ही देखें

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


