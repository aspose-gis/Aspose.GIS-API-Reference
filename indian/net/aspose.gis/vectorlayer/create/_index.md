---
title: "VectorLayer.Create"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorLayer मेथड। लेयर बनाता है और नई सुविधाएँ जोड़ने के लिए इसे खोलता है"
type: docs
weight: 10
url: /hi/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

लेयर बनाता है और नई फीचर्स जोड़ने के लिए इसे खोलता है।

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |

### रिटर्न वैल्यू

एक केवल-लेखन लेयर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

लेयर बनाता है और नई फीचर्स जोड़ने के लिए इसे खोलता है।

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक केवल-लेखन लेयर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

लेयर बनाता है और नई फीचर्स जोड़ने के लिए इसे खोलता है।

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |

### रिटर्न वैल्यू

एक केवल-लेखन लेयर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

लेयर बनाता है और नई फीचर्स जोड़ने के लिए इसे खोलता है।

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक केवल-लेखन लेयर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल में फीचर लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

एक [`VectorLayer`](../) का उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर द्वारा स्पैशियल रेफ़रेंस सिस्टम समर्थित नहीं है। यह जांचने के लिए कि स्पैशियल रेफ़रेंस सिस्टम समर्थित है या नहीं, [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) का उपयोग करें। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

एक [`VectorLayer`](../) का उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर द्वारा स्पैशियल रेफ़रेंस सिस्टम समर्थित नहीं है। यह जांचने के लिए कि स्पैशियल रेफ़रेंस सिस्टम समर्थित है या नहीं, [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) का उपयोग करें। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

एक [`VectorLayer`](../) का उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर द्वारा स्पैशियल रेफ़रेंस सिस्टम समर्थित नहीं है। यह जांचने के लिए कि स्पैशियल रेफ़रेंस सिस्टम समर्थित है या नहीं, [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) का उपयोग करें। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| driver | FileDriver | उपयोग करने के लिए ड्राइवर। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

एक [`VectorLayer`](../) का उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पाथ `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर द्वारा स्पैशियल रेफ़रेंस सिस्टम समर्थित नहीं है। यह जांचने के लिए कि स्पैशियल रेफ़रेंस सिस्टम समर्थित है या नहीं, [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) का उपयोग करें। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


