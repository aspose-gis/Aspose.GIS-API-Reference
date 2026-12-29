---
title: "FileGdbDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileGdbDriver मेथड. डेटासेट खोलता है"
type: docs
weight: 80
url: /hi/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

डेटासेट खोलता है।

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | डेटासेट का पाथ। |
| विकल्प | FileGdbOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../../../aspose.gis/dataset/) का।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../../aspose.gis/gisexception/) | डेटासेट से लेयर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |

### साथ ही देखें

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

डेटासेट खोलता है।

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | डेटासेट का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../../../aspose.gis/dataset/) का।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../../aspose.gis/gisexception/) | डेटासेट से लेयर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |

### साथ ही देखें

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

डेटासेट खोलता है।

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | डेटासेट का पाथ। |
| विकल्प | FileGdbOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../../../aspose.gis/dataset/) का।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../../aspose.gis/gisexception/) | डेटासेट से लेयर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर डेटासेट नहीं खोल सकता (देखें [`CanOpenDatasets`](../canopendatasets/)). |

### साथ ही देखें

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


