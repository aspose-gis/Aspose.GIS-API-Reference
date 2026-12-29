---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileDriver मेथड। लेयर बनाता है और उसे जोड़ने के लिए खोलता है।"
type: docs
weight: 60
url: /hi/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(string path)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |

### रिटर्न वैल्यू

[`VectorLayer`](../../vectorlayer/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं बना सकता (देखें [`CanCreateLayers`](../cancreatelayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(AbstractPath path)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |

### रिटर्न वैल्यू

[`VectorLayer`](../../vectorlayer/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं बना सकता (देखें [`CanCreateLayers`](../cancreatelayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

[`VectorLayer`](../../vectorlayer/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं बना सकता (देखें [`CanCreateLayers`](../cancreatelayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

[`VectorLayer`](../../vectorlayer/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं बना सकता (देखें [`CanCreateLayers`](../cancreatelayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

[`VectorLayer`](../../vectorlayer/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित नहीं है। यह जांचने के लिए कि स्पैशियल रेफ़रेंस सिस्टम समर्थित है या नहीं, [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) का उपयोग करें। |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

[`VectorLayer`](../../vectorlayer/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित नहीं है। यह जांचने के लिए कि स्पैशियल रेफ़रेंस सिस्टम समर्थित है या नहीं, [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) का उपयोग करें। |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

[`VectorLayer`](../../vectorlayer/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित नहीं है। यह जांचने के लिए कि स्पैशियल रेफ़रेंस सिस्टम समर्थित है या नहीं, [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) का उपयोग करें। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं बना सकता (देखें [`CanCreateLayers`](../cancreatelayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

[`VectorLayer`](../../vectorlayer/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित नहीं है। यह जांचने के लिए कि स्पैशियल रेफ़रेंस सिस्टम समर्थित है या नहीं, [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) का उपयोग करें। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं बना सकता (देखें [`CanCreateLayers`](../cancreatelayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


