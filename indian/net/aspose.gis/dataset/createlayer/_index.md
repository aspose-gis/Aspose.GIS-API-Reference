---
title: "Dataset.CreateLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Dataset मेथड। एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है।"
type: docs
weight: 70
url: /hi/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public virtual VectorLayer CreateLayer()
```

### रिटर्न वैल्यू

एक [`VectorLayer`](../../vectorlayer/) जिसे लिखने के लिए खोला गया है।

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | नए लेयर का स्पैशियल रेफ़रेंस सिस्टम। |

### रिटर्न वैल्यू

एक [`VectorLayer`](../../vectorlayer/) जिसे लिखने के लिए खोला गया है।

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| विकल्प | DriverOptions | खोलने के विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | नए लेयर का स्पैशियल रेफ़रेंस सिस्टम। |

### रिटर्न वैल्यू

एक [`VectorLayer`](../../vectorlayer/) जिसे लिखने के लिए खोला गया है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NotSupportedException | इस डेटासेट के लिए लेयर निर्माण समर्थित नहीं है। |
| IOException | एक I/O त्रुटि हुई। |
| [GisException](../../gisexception/) | लेयर बनाते समय त्रुटि। |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

निर्दिष्ट नाम के साथ एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | लेयर का नाम। |
| spatialReferenceSystem | SpatialReferenceSystem | नए लेयर का स्पैशियल रेफ़रेंस सिस्टम। |

### रिटर्न वैल्यू

एक [`VectorLayer`](../../vectorlayer/) जिसे लिखने के लिए खोला गया है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NotSupportedException | इस डेटासेट के लिए लेयर निर्माण समर्थित नहीं है। |
| IOException | एक I/O त्रुटि हुई। |
| [GisException](../../gisexception/) | लेयर बनाते समय त्रुटि। |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

निर्दिष्ट नाम के साथ एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | लेयर का नाम। |
| विकल्प | DriverOptions | खोलने के विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | नए लेयर का स्पैशियल रेफ़रेंस सिस्टम। |

### रिटर्न वैल्यू

एक [`VectorLayer`](../../vectorlayer/) जिसे लिखने के लिए खोला गया है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NotSupportedException | इस डेटासेट के लिए लेयर निर्माण समर्थित नहीं है। |
| IOException | एक I/O त्रुटि हुई। |
| [GisException](../../gisexception/) | लेयर बनाते समय त्रुटि। |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


