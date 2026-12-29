---
title: "IGeometry.Intersects"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि. निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा के साथ प्रतिच्छेद करती है या नहीं"
type: docs
weight: 270
url: /hi/net/aspose.gis.geometries/igeometry/intersects/
---
## Intersects(Extent) {#intersects}

निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा को प्रतिच्छेद करती है या नहीं।

```csharp
public bool Intersects(Extent extent)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| एक्स्टेंट | एक्स्टेंट | एक्स्टेंट। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति विस्तार को प्रतिच्छेद करती है; `false` अन्यथा.

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |

### साथ ही देखें

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति प्रतिच्छेद करते हैं या नहीं।

```csharp
public bool Intersects(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति "स्थानिक रूप से प्रतिच्छेद" करती है किसी अन्य ज्यामिति के साथ। `false` अन्यथा.

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) ज्यामितियों के समान नहीं हैं। आप समान स्थानिक संदर्भ प्रणाली में ज्यामितियों को परिवर्तित करने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह विधि के बराबर है:

```csharp
!this.Disjoint(other);
```

यह [`Disjoint`](../disjoint/) का नकारात्मक है। अधिक विवरण के लिए [`Disjoint`](../disjoint/) देखें।

### साथ ही देखें

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


