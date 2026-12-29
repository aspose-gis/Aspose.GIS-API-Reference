---
title: "Dataset.Open"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Dataset method. डेटासेट खोलता है"
type: docs
weight: 20
url: /hi/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

डेटासेट खोलता है।

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | डेटासेट का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../).

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

डेटासेट खोलता है।

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | डेटासेट का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../).

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

डेटासेट खोलता है।

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | डेटासेट का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../).

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

डेटासेट खोलता है।

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | डेटासेट का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../).

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

डेटासेट खोलता है।

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| कनेक्शन | IDbConnection | डेटाबेस से कनेक्शन खोला गया। |
| driver | DatabaseDriver | उपयोग करने के लिए ड्राइवर। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../).

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


