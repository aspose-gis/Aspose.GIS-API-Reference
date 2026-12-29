---
title: "क्लास VectorMapLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Rendering.VectorMapLayer क्लास। मानचित्र के अंदर एक लेयर जो वेक्टर लेयर डेटा का प्रतिनिधित्व करती है।"
type: docs
weight: 4450
url: /hi/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

एक लेयर [`Map`](../map/) के अंदर जो वेक्टर लेयर डेटा का प्रतिनिधित्व करती है।

```csharp
public class VectorMapLayer : MapLayer
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | डिफ़ॉल्ट सिम्बोलाइज़र के साथ नया इंस्टेंस बनाता है। |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | डिफ़ॉल्ट सिम्बोलाइज़र के साथ नया इंस्टेंस बनाता है। |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | डिफ़ॉल्ट सिम्बोलाइज़र के साथ नया इंस्टेंस बनाता है। |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | नया इंस्टेंस बनाता है। |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | डिफ़ॉल्ट सिम्बोलाइज़र के साथ नया इंस्टेंस बनाता है। |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | नया इंस्टेंस बनाता है। |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | नया इंस्टेंस बनाता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | इस `VectorMapLayer` द्वारा प्रतिनिधित्व किया गया फीचर्स अनुक्रम। |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | मानचित्र लेयर के वार्प विकल्प निर्दिष्ट करता है। |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | लेयर की अपारदर्शिता। |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | लेयर के फीचर्स को रेंडर करने के लिए उपयोग किया जाने वाला सिम्बोलाइज़र। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | संसाधनों को मुक्त करता है। |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | निर्दिष्ट पथ पर स्थित Styled Layer Descriptor फ़ाइल से स्टाइल आयात करता है। |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | निर्दिष्ट पथ पर स्थित Styled Layer Descriptor फ़ाइल से स्टाइल आयात करता है। |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | निर्दिष्ट Styled Layer Descriptor स्ट्रिंग से स्टाइल आयात करता है। |

### साथ ही देखें

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


