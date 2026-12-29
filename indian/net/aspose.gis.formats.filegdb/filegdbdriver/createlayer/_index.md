---
title: "FileGdbDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileGdbDriver मेथड। एक लेयर बनाता है और नई फीचर जोड़ने के लिए इसे खोलता है"
type: docs
weight: 60
url: /hi/net/aspose.gis.formats.filegdb/filegdbdriver/createlayer/
---
## CreateLayer(string, FileGdbOptions) {#createlayer_8}

एक लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| विकल्प | FileGdbOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

[`VectorLayer`](../../../aspose.gis/vectorlayer/) का एक उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | लेयर पहले से मौजूद है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, FileGdbOptions, SpatialReferenceSystem) {#createlayer_9}

एक लेयर बनाता है और उसे जोड़ने (append) के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| विकल्प | FileGdbOptions | ड्राइवर-विशिष्ट विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

[`VectorLayer`](../../../aspose.gis/vectorlayer/) का एक उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | लेयर पहले से मौजूद है। |
| NotSupportedException | ड्राइवर द्वारा स्थानिक संदर्भ प्रणाली समर्थित नहीं है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

एक लेयर बनाता है और उसे जोड़ने (append) के लिए खोलता है।

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

[`VectorLayer`](../../../aspose.gis/vectorlayer/) का एक उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | लेयर पहले से मौजूद है। |
| NotSupportedException | ड्राइवर द्वारा स्थानिक संदर्भ प्रणाली समर्थित नहीं है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, FileGdbOptions, SpatialReferenceSystem) {#createlayer_3}

एक लेयर बनाता है और उसे जोड़ने (append) के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(AbstractPath path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| विकल्प | FileGdbOptions | ड्राइवर-विशिष्ट विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

[`VectorLayer`](../../../aspose.gis/vectorlayer/) का एक उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | लेयर पहले से मौजूद है। |
| NotSupportedException | ड्राइवर द्वारा स्थानिक संदर्भ प्रणाली समर्थित नहीं है। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


