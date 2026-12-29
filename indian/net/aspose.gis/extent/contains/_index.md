---
title: "Extent.Contains"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Extent मेथड। निर्धारित करता है कि यह विस्तार तर्कों द्वारा परिभाषित निर्देशांक को सम्मिलित करता है या नहीं"
type: docs
weight: 120
url: /hi/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

निर्धारित करता है कि यह विस्तार तर्कों द्वारा परिभाषित एक निर्देशांक को सम्मिलित करता है या नहीं।

```csharp
public bool Contains(double x, double y)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| x | Double | निर्देशांक का X। |
| y | Double | निर्देशांक का Y। |

### रिटर्न वैल्यू

मान, जो दर्शाता है कि निर्देशांक बाउंडिंग बॉक्स के भीतर है या नहीं।

## टिप्पणियाँ

इस [`Extent`](../) की सीमाओं पर स्थित निर्देशांक को इस [`Extent`](../) द्वारा सम्मिलित माना जाता है।

### साथ ही देखें

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

निर्धारित करता है कि यह विस्तार तर्क को सम्मिलित करता है या नहीं।

```csharp
public bool Contains(Extent extent)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| एक्स्टेंट | एक्स्टेंट | एक अन्य एक्स्टेंट। |

### रिटर्न वैल्यू

मान, जो दर्शाता है कि यह विस्तार तर्क को सम्मिलित करता है या नहीं।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) इस एक्स्टेंट और तर्क दोनों `null` नहीं हैं और एक दूसरे के बराबर नहीं हैं। |

## टिप्पणियाँ

इस [`Extent`](../) की सीमाओं पर स्थित निर्देशांक को इस [`Extent`](../) द्वारा सम्मिलित माना जाता है। इस कारण, समान विस्तारों को एक-दूसरे को सम्मिलित करने वाला माना जाता है।

### साथ ही देखें

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

निर्धारित करता है कि यह विस्तार तर्क को सम्मिलित करता है या नहीं।

```csharp
public bool Contains(IGeometry geometry)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ज्यामिति | IGeometry | समावेशन की जाँच के लिए एक ज्यामिति। |

### रिटर्न वैल्यू

मान, जो दर्शाता है कि यह विस्तार तर्क को सम्मिलित करता है या नहीं।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) इस एक्स्टेंट और तर्क दोनों `null` नहीं हैं और एक दूसरे के बराबर नहीं हैं। |

## टिप्पणियाँ

इस [`Extent`](../) की सीमाओं पर स्थित निर्देशांक को इस [`Extent`](../) द्वारा सम्मिलित माना जाता है।

### साथ ही देखें

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


