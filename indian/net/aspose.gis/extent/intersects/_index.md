---
title: "Extent.Intersects"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Extent मेथड। निर्धारित करता है कि यह एक्स्टेंट तर्क के साथ प्रतिच्छेद करता है या नहीं"
type: docs
weight: 190
url: /hi/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

निर्धारित करता है कि यह विस्तार तर्क के साथ प्रतिच्छेद करता है या नहीं।

```csharp
public bool Intersects(Extent extent)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| एक्स्टेंट | एक्स्टेंट | एक अन्य एक्स्टेंट। |

### रिटर्न वैल्यू

मान, जो दर्शाता है कि यह एक्स्टेंट तर्क के साथ प्रतिच्छेद करता है या नहीं।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) इस एक्स्टेंट और तर्क दोनों `null` नहीं हैं और एक दूसरे के बराबर नहीं हैं। |

### साथ ही देखें

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

निर्धारित करता है कि यह विस्तार तर्क के साथ प्रतिच्छेद करता है या नहीं।

```csharp
public bool Intersects(IGeometry geometry)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ज्यामिति | IGeometry | एक ज्यामिति जो प्रतिच्छेद के लिए परीक्षण करती है |

### रिटर्न वैल्यू

मान, जो दर्शाता है कि यह एक्स्टेंट तर्क के साथ प्रतिच्छेद करता है या नहीं।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) इस एक्स्टेंट और तर्क दोनों `null` नहीं हैं और एक दूसरे के बराबर नहीं हैं। |

### साथ ही देखें

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


