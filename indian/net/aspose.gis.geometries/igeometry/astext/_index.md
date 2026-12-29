---
title: "IGeometry.AsText"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry method. इस ज्यामिति को उसके WellKnown Text प्रतिनिधित्व में अनुवादित करता है"
type: docs
weight: 120
url: /hi/net/aspose.gis.geometries/igeometry/astext/
---
## AsText() {#astext}

इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है।

```csharp
public string AsText()
```

### रिटर्न वैल्यू

इस ज्यामिति का Well-Known Text प्रतिनिधित्व।

## टिप्पणियाँ

इस विधि का आउटपुट Iso WKT वैरिएंट में है।

### साथ ही देखें

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
| NotSupportedException | अनुरोधित WKT वैरिएंट द्वारा यह ज्यामिति समर्थित नहीं है। निम्नलिखित ज्यामितियों को केवल Iso WKT वैरिएंट द्वारा समर्थित किया जाता है: [`CircularString`](../../circularstring/)[`CompoundCurve`](../../compoundcurve/)[`CurvePolygon`](../../curvepolygon/)[`MultiCurve`](../../multicurve/)[`MultiSurface`](../../multisurface/) सभी अन्य ज्यामितियों को किसी भी WKT वैरिएंट द्वारा समर्थित किया जाता है। |
| ArgumentOutOfRangeException | *variant* एक मान्य [`WktVariant`](../../wktvariant/) नहीं है। |

### साथ ही देखें

* enum [WktVariant](../../wktvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


