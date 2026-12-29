---
title: "FileDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileDriver मेथड। लेयर को पढ़ने के लिए खोलता है।"
type: docs
weight: 90
url: /hi/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

लेयर को पढ़ने के लिए खोलता है।

```csharp
public VectorLayer OpenLayer(string path)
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
| [GisException](../../gisexception/) | फ़ाइल से फीचर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं खोल सकता (देखें [`CanOpenLayers`](../canopenlayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

लेयर को पढ़ने के लिए खोलता है।

```csharp
public VectorLayer OpenLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | फ़ाइल से फीचर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं खोल सकता (देखें [`CanOpenLayers`](../canopenlayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

लेयर को पढ़ने के लिए खोलता है।

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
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
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | फ़ाइल से फीचर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं खोल सकता (देखें [`CanOpenLayers`](../canopenlayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

लेयर को पढ़ने के लिए खोलता है।

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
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
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | फ़ाइल से फीचर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर वेक्टर लेयर्स नहीं खोल सकता (देखें [`CanOpenLayers`](../canopenlayers/)). |

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


