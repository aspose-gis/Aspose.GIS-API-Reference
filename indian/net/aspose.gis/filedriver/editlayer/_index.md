---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileDriver मेथड। संपादन के लिए लेयर खोलता है।"
type: docs
weight: 70
url: /hi/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

लेयर को संपादन के लिए खोलता है।

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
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

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

लेयर को संपादन के लिए खोलता है।

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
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
| NotSupportedException | ड्राइवर लेयर्स को संपादित नहीं कर सकता। |
| IOException | एक I/O त्रुटि हुई। |

## टिप्पणियाँ

ड्राइवर सभी फीचर्स के साथ एक आंतरिक लेयर बनाता है। लेकिन हमारे पास RAM के बजाय डिस्क स्पेस उपयोग करने का विकल्प है। संसाधनों के अधिक अनुकूल उपयोग के लिए ड्राइवर उपलब्ध हैं (विशिष्ट ड्राइवर दस्तावेज़ देखें)। साथ ही, यदि ड्राइवर लेयर्स बना और खोल सकता है तो वह लेयर को संपादित भी कर सकता है।

### साथ ही देखें

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


