---
title: "क्लास Map"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Rendering.Map क्लास। Map लेयर्स का एक संग्रह है जिसे Renderer के माध्यम से एक‑दूसरे के ऊपर रेंडर किया जा सकता है।"
type: docs
weight: 4170
url: /hi/net/aspose.gis.rendering/map/
---
## Map class

Map लेयर्स का एक संग्रह है जिसे एक‑दूसरे के ऊपर [`Renderer`](../renderer/) के माध्यम से रेंडर किया जा सकता है।

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Map](map/#constructor)() | `Map` क्लास का नया इंस्टेंस बनाता है। |
| [Map](map/#constructor_1)(Measurement, Measurement) | `Map` क्लास का नया इंस्टेंस बनाता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | मानचित्र का बैकग्राउंड रंग। डिफ़ॉल्ट रूप से ट्रांसपेरेंट। |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | मानचित्र में लेयर्स की संख्या प्राप्त करता है। |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | रेंडर करने के लिए मानचित्र की सीमाएँ निर्दिष्ट करता है। यदि `null` सेट किया जाता है, तो रेंडरिंग के दौरान सभी लेयर्स की सभी ज्योमेट्री को शामिल करने के लिए विस्तार की गणना की जाती है। |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | मानचित्र की दृश्य ऊँचाई। |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | निर्दिष्ट इंडेक्स पर लेयर प्राप्त करता है। |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | विस्तार में जोड़ने के लिए पैडिंग निर्दिष्ट करता है। |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | इस मानचित्र को रेंडर करने और [`Measurement`](../measurement/) के बीच रूपांतरण के लिए उपयोग की जाने वाली रेज़ोल्यूशन। डिफ़ॉल्ट 96। |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | मानचित्र का `[SpatialReferenceSystem](./spatialreferencesystem/)`। |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | मानचित्र की दृश्य चौड़ाई। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | एक [`VectorMapLayer`](../vectormaplayer/) बनाता है और मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है। |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | मानचित्र में एक लेयर जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है। |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | एक [`VectorMapLayer`](../vectormaplayer/) बनाता है और मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है। |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | डिफ़ॉल्ट सिम्बोलाइज़र के साथ एक [`VectorMapLayer`](../vectormaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है। |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | एक [`VectorMapLayer`](../vectormaplayer/) बनाता है और मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है। |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | डिफ़ॉल्ट कलराइज़र के साथ एक [`RasterMapLayer`](../rastermaplayer/) बनाता है और इसे मानचित्र में जोड़ता है। |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | एक [`VectorMapLayer`](../vectormaplayer/) बनाता है और मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है। |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | एक [`VectorMapLayer`](../vectormaplayer/) बनाता है और मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है। |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | एक [`VectorMapLayer`](../vectormaplayer/) बनाता है और मानचित्र में जोड़ता है। लेयर्स को जोड़ने के क्रम में रेंडर किया जाता है। |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | संसाधनों को मुक्त करता है। |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | एक एनेमरेटर लौटाता है जो मानचित्र में लेयर्स के माध्यम से इटरेट करता है। |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | मानचित्र को एक फ़ाइल में रेंडर करता है। |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | मानचित्र को एक फ़ाइल में रेंडर करता है। |

### साथ ही देखें

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


