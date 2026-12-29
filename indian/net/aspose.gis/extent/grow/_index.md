---
title: "Extent.Grow"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Extent विधि। इस विस्तार को बढ़ाता है ताकि यह तर्क को शामिल करे।"
type: docs
weight: 160
url: /hi/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

इस विस्तार को बढ़ाता है ताकि यह तर्क को सम्मिलित करे।

```csharp
public void Grow(Extent extent)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| एक्स्टेंट | एक्स्टेंट | अन्य विस्तार। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) इस एक्स्टेंट और तर्क दोनों `null` नहीं हैं और एक दूसरे के बराबर नहीं हैं। |

## टिप्पणियाँ

यदि इस SRS का [`SpatialReferenceSystem`](../spatialreferencesystem/) `null` है तो इसे तर्क के SRS से अपडेट किया जाता है।

### साथ ही देखें

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

इस विस्तार को बढ़ाता है ताकि यह निर्दिष्ट बिंदु को सम्मिलित करे।

```csharp
public void Grow(double x, double y)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| x | Double | शामिल करने के लिए X निर्देशांक। |
| y | Double | शामिल करने के लिए Y निर्देशांक। |

### साथ ही देखें

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


