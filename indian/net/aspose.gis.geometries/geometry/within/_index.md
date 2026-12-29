---
title: "Geometry.Within"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा के भीतर है या नहीं"
type: docs
weight: 450
url: /hi/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा के भीतर है या नहीं।

```csharp
public bool Within(Extent extent)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| एक्स्टेंट | एक्स्टेंट | एक्स्टेंट। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति सीमा के भीतर है; `false` अन्यथा।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |

### साथ ही देखें

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के भीतर है या नहीं।

```csharp
public bool Within(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति "spatially within" किसी अन्य ज्यामिति के भीतर है। `false` अन्यथा।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह विधि परीक्षण करती है कि क्या एक ज्यामिति DE-9IM इंटरसेक्शन मैट्रिक्स के संदर्भ में दूसरी के भीतर है। एक ज्यामिति दूसरी के भीतर होती है, यदि दूसरी ज्यामिति उस ज्यामिति के सभी बिंदुओं को सम्मिलित करती है और ज्यामितियों के अंतःस्थल प्रतिच्छेदित होते हैं। यह विधि के बराबर है:

```csharp
this.Relate(other, "T*F**F***");
```

DE-9IM और "spatially within" संबंध के बारे में अधिक विवरण के लिए OpenGIS Simple Features Specification देखें।

### साथ ही देखें

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


