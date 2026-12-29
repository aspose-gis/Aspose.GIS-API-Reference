---
title: "Map.Extent"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Map प्रॉपर्टी। मानचित्र को रेंडर करने के लिए सीमाएँ निर्दिष्ट करता है। यदि null पर सेट किया जाता है तो सभी लेयर्स में सभी ज्यामितियों को शामिल करने के लिए रेंडरिंग के दौरान एक्सटेंट की गणना की जाती है।"
type: docs
weight: 40
url: /hi/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

रेंडर करने के लिए मानचित्र की सीमाएँ निर्दिष्ट करता है। यदि `null` सेट किया जाता है, तो रेंडरिंग के दौरान सभी लेयर्स की सभी ज्योमेट्री को शामिल करने के लिए विस्तार की गणना की जाती है।

```csharp
public Extent Extent { get; set; }
```

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) `false` है।[`Width`](../../../aspose.gis/extent/width/) शून्य से कम या बराबर है।[`Height`](../../../aspose.gis/extent/height/) शून्य से कम या बराबर है।[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) `null` है। |

## टिप्पणियाँ

यदि एक्सटेंट का spatial reference system मानचित्र के spatial reference system के बराबर नहीं है, तो रेंडरिंग के दौरान एक्सटेंट को लक्ष्य spatial reference system में परिवर्तित किया जाता है।

### साथ ही देखें

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


