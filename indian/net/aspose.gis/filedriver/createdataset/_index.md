---
title: "FileDriver.CreateDataset"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileDriver मेथड। एक डेटासेट बनाता है।"
type: docs
weight: 50
url: /hi/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

एक डेटासेट बनाता है।

```csharp
public Dataset CreateDataset(string path)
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
| [GisException](../../gisexception/) | डेटासेट बनाते समय त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | डेटासेट पहले से मौजूद है। |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

एक डेटासेट बनाता है।

```csharp
public Dataset CreateDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | डेटासेट बनाते समय त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | डेटासेट पहले से मौजूद है। |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

एक डेटासेट बनाता है।

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | डेटासेट बनाते समय त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | डेटासेट पहले से मौजूद है। |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

एक डेटासेट बनाता है।

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | डेटासेट बनाते समय त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | डेटासेट पहले से मौजूद है। |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


