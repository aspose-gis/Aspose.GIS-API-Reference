---
title: "क्लास LayeredSymbolizer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer क्लास। एक सिम्बोलाइज़र जो कई अन्य सिम्बोलाइज़र को रेंडर करता है।"
type: docs
weight: 4280
url: /hi/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

एक सिम्बोलाइज़र जो कई अन्य सिम्बोलाइज़र को रेंडर करता है।

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | नया इंस्टेंस बनाता है। |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | नया इंस्टेंस बनाता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | सिम्बोलाइज़र की संख्या प्राप्त करता है। |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | निर्दिष्ट इंडेक्स पर सिम्बोलाइज़र प्राप्त करता है। |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | रेंडरिंग क्रम निर्धारित करता है। ByFeatures - फीचर के लिए सभी सिम्बोलाइज़र को रेंडर करता है, फिर अगले फीचर पर जाता है। ByLayers - सिम्बोलाइज़र के साथ सभी फीचर को रेंडर करता है, फिर अगले सिम्बोलाइज़र पर जाता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | निर्दिष्ट सिम्बोलाइज़र को जोड़ता है। |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | एक इटरेटर लौटाता है जो संग्रह के माध्यम से पुनरावृति करता है। |

### साथ ही देखें

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


