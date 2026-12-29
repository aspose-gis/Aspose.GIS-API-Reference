---
title: "FileDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileDriver मेथड। डेटासेट खोलता है"
type: docs
weight: 80
url: /hi/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

डेटासेट खोलता है।

```csharp
public Dataset OpenDataset(string path)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | डेटासेट का पाथ। |

### रिटर्न वैल्यू

[`Dataset`](../../dataset/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

डेटासेट खोलता है।

```csharp
public Dataset OpenDataset(AbstractPath path)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | डेटासेट का पाथ। |

### रिटर्न वैल्यू

[`Dataset`](../../dataset/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

डेटासेट खोलता है।

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | डेटासेट का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

[`Dataset`](../../dataset/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

डेटासेट खोलता है।

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | डेटासेट का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

[`Dataset`](../../dataset/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


