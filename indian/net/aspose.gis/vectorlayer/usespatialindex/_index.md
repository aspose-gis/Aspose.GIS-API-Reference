---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorLayer मेथड। WhereIntersects और NearestTo जैसे फ़िल्टर मेथड्स में एट्रिब्यूट मान द्वारा फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनः निर्माण के लिए forceRebuild का उपयोग करें।"
type: docs
weight: 210
url: /hi/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

एट्रिब्यूट मान द्वारा फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है, जैसे कि [`WhereIntersects`](../../featuressequence/whereintersects/) और [`NearestTo`](../nearestto/) फ़िल्टर मेथड्स में। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। *forceRebuild* का उपयोग करके इंडेक्स को पुनः बनाएं।

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| indexPath | String | इंडेक्स फ़ाइल का पथ। |
| forceRebuild | बूलियन | क्या इंडेक्स को पुनः बनाना है, भले ही वह पहले से मौजूद हो। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| IOException | एक I/O त्रुटि हुई। |
| InvalidOperationException | स्पैशियल इंडेक्स इस लेयर के लिए पहले ही लोड हो चुका है। |
| [GisException](../../gisexception/) | फ़ाइल मौजूद है और यह Aspose.GIS द्वारा बनाई गई स्पैशियल इंडेक्स फ़ाइल नहीं है। |

### साथ ही देखें

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

एट्रिब्यूट मान द्वारा फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है, जैसे कि [`WhereIntersects`](../../featuressequence/whereintersects/) और [`NearestTo`](../nearestto/) फ़िल्टर मेथड्स में। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। *forceRebuild* का उपयोग करके इंडेक्स को पुनः बनाएं।

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| indexPath | AbstractPath | इंडेक्स फ़ाइल का पथ। |
| forceRebuild | बूलियन | क्या इंडेक्स को पुनः बनाना है, भले ही वह पहले से मौजूद हो। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| IOException | एक I/O त्रुटि हुई। |
| InvalidOperationException | स्पैशियल इंडेक्स इस लेयर के लिए पहले ही लोड हो चुका है। |
| [GisException](../../gisexception/) | फ़ाइल मौजूद है और यह Aspose.GIS द्वारा बनाई गई स्पैशियल इंडेक्स फ़ाइल नहीं है। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


