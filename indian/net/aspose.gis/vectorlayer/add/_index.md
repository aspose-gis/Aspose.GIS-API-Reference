---
title: "VectorLayer.Add"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorLayer मेथड। यदि VectorLayers ड्राइवर द्वारा समर्थित हो तो नई फ़ीचर को परत में जोड़ता है।"
type: docs
weight: 80
url: /hi/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

यदि [`VectorLayer`](../) के [`Driver`](../driver/) द्वारा समर्थित हो तो नई फ़ीचर को परत में जोड़ता है।

```csharp
public virtual void Add(Feature feature)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| feature | Feature | जोड़ने के लिए फ़ीचर। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यदि परत केवल-पढ़ने योग्य है तो यह फेंका जाता है। |

### साथ ही देखें

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

यदि [`VectorLayer`](../) के [`Driver`](../driver/) द्वारा समर्थित हो तो निर्दिष्ट शैली के साथ नई फ़ीचर को परत में जोड़ता है।

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| feature | Feature | जोड़ने के लिए फ़ीचर। |
| style | IFeatureStyle | फ़ीचर शैली। अनुपलब्ध शैली दर्शाने के लिए `null` का उपयोग करें। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यदि परत शैलियों का समर्थन नहीं करती या परत केवल-पढ़ने योग्य है तो यह फेंका जाता है। |
| InvalidOperationException | यदि संपादन योग्य परत शैलियों का समर्थन नहीं करती तो यह फेंका जाता है। |
| ArgumentException | यदि शैली ड्राइवर प्रकार से मेल नहीं खाती तो यह फेंका जाता है। |

### साथ ही देखें

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


