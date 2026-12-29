---
title: "Geometry.AsText"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। इस ज्यामिति को उसके WellKnown Text प्रतिनिधित्व में अनुवादित करता है"
type: docs
weight: 130
url: /hi/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है।

```csharp
public string AsText()
```

### रिटर्न वैल्यू

इस ज्यामिति का Well-Known Text प्रतिनिधित्व।

## टिप्पणियाँ

इस विधि का आउटपुट Iso WKT वैरिएंट में है। डिफ़ॉल्ट संख्यात्मक स्वरूप [`General`](../../../aspose.gis/numericformat/general/) है ("0" सटीकता के साथ)।

### साथ ही देखें

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है।

```csharp
public string AsText(WktVariant variant)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| वेरिएंट | WktVariant | उपयोग करने के लिए Well-Known Text वैरिएंट। |

### रिटर्न वैल्यू

इस ज्यामिति का Well-Known Text प्रतिनिधित्व।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NotSupportedException | Geometry को अनुरोधित WKT वैरिएंट में प्रतिनिधित्व नहीं किया जा सकता। वर्तमान में यह तब होता है जब ज्यामिति का [`HasCurveGeometry`](../hascurvegeometry/) `true` हो और WKT वैरिएंट SimpleFeatureAccessOutdated हो। |
| ArgumentOutOfRangeException | *variant* एक मान्य [`WktVariant`](../../wktvariant/) नहीं है। |

## टिप्पणियाँ

डिफ़ॉल्ट संख्यात्मक स्वरूप [`General`](../../../aspose.gis/numericformat/general/) है ("0" सटीकता के साथ)।

### साथ ही देखें

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है।

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| वेरिएंट | WktVariant | उपयोग करने के लिए Well-Known Text वैरिएंट। |
| format | NumericFormat | स्ट्रिंग में रूपांतरण के लिए निर्देशांक स्वरूप। इसे प्राप्त करने के लिए देखें [`NumericFormat`](../../../aspose.gis/numericformat/)। |

### रिटर्न वैल्यू

इस ज्यामिति का Well-Known Text प्रतिनिधित्व।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NotSupportedException | Geometry को अनुरोधित WKT वैरिएंट में प्रतिनिधित्व नहीं किया जा सकता। वर्तमान में यह तब होता है जब ज्यामिति का [`HasCurveGeometry`](../hascurvegeometry/) `true` हो और WKT वैरिएंट SimpleFeatureAccessOutdated हो। |
| ArgumentOutOfRangeException | *variant* एक मान्य [`WktVariant`](../../wktvariant/) नहीं है। |

### साथ ही देखें

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


