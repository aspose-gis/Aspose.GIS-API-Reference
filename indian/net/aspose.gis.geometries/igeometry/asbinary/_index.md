---
title: "IGeometry.AsBinary"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि. इस ज्यामिति को उसके WellKnown Binary प्रतिनिधित्व में अनुवादित करता है"
type: docs
weight: 100
url: /hi/net/aspose.gis.geometries/igeometry/asbinary/
---
## AsBinary() {#asbinary}

इस ज्यामिति को उसके Well-Known Binary प्रतिनिधित्व में परिवर्तित करता है।

```csharp
public byte[] AsBinary()
```

### रिटर्न वैल्यू

इस ज्योमेट्री का Well-Known Binary प्रतिनिधित्व।

## टिप्पणियाँ

इस मेथड का आउटपुट Iso WKB variant में है।

### साथ ही देखें

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

इस ज्यामिति को उसके Well-Known Binary प्रतिनिधित्व में परिवर्तित करता है।

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| वेरिएंट | WkbVariant | उपयोग करने के लिए Well-Known Binary वेरिएंट। |

### रिटर्न वैल्यू

इस ज्योमेट्री का Well-Known Binary प्रतिनिधित्व।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NotSupportedException | Geometry को अनुरोधित WKB वेरिएंट में प्रस्तुत नहीं किया जा सकता। वर्तमान में यह तब होता है जब ज्योमेट्री का [`HasCurveGeometry`](../hascurvegeometry/) `true` हो और WKB वेरिएंट SimpleFeatureAccessOutdated हो। |
| ArgumentOutOfRangeException | *वेरिएंट* एक वैध [`WkbVariant`](../../wkbvariant/) नहीं है। |

### साथ ही देखें

* enum [WkbVariant](../../wkbvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


