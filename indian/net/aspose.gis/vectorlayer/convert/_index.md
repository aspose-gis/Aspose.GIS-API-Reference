---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorLayer मेथड। परत को किसी अलग प्रारूप में परिवर्तित करता है।"
type: docs
weight: 220
url: /hi/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

लेयर को किसी अलग फ़ॉर्मेट में परिवर्तित करें।

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| sourcePath | String | परिवर्तित किए जाने वाले लेयर का पथ। |
| sourceDriver | FileDriver | स्रोत लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| destinationPath | String | परिवर्तन के परिणामस्वरूप निर्मित लेयर का पथ। |
| destinationDriver | FileDriver | गंतव्य लेयर के लिए फ़ॉर्मेट ड्राइवर। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पथों में से कोई भी `null` है। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

लेयर को किसी अलग फ़ॉर्मेट में परिवर्तित करें।

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| sourcePath | AbstractPath | परिवर्तित किए जाने वाले लेयर का पथ। |
| sourceDriver | FileDriver | स्रोत लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| destinationPath | AbstractPath | परिवर्तन के परिणामस्वरूप निर्मित लेयर का पथ। |
| destinationDriver | FileDriver | गंतव्य लेयर के लिए फ़ॉर्मेट ड्राइवर। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पथों में से कोई भी `null` है। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

लेयर को किसी अलग फ़ॉर्मेट में परिवर्तित करें।

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| sourcePath | String | परिवर्तित किए जाने वाले लेयर का पथ। |
| sourceDriver | FileDriver | स्रोत लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| destinationPath | String | परिवर्तन के परिणामस्वरूप निर्मित लेयर का पथ। |
| destinationDriver | FileDriver | गंतव्य लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| विकल्प | ConversionOptions | परिवर्तन प्रक्रिया के विकल्प। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पथों में से कोई भी `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | *options* में निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम *destinationDriver* द्वारा समर्थित नहीं है। |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | स्रोत स्पैशियल रेफ़रेंस सिस्टम से लक्ष्य स्पैशियल रेफ़रेंस सिस्टम तक फीचर जियोमेट्री का रूपांतरण विफल रहा। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

लेयर को किसी अलग फ़ॉर्मेट में परिवर्तित करें।

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| sourcePath | AbstractPath | परिवर्तित किए जाने वाले लेयर का पथ। |
| sourceDriver | FileDriver | स्रोत लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| destinationPath | AbstractPath | परिवर्तन के परिणामस्वरूप निर्मित लेयर का पथ। |
| destinationDriver | FileDriver | गंतव्य लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| विकल्प | ConversionOptions | परिवर्तन प्रक्रिया के विकल्प। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | पथों में से कोई भी `null` है। |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | *options* में निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम *destinationDriver* द्वारा समर्थित नहीं है। |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | स्रोत स्पैशियल रेफ़रेंस सिस्टम से लक्ष्य स्पैशियल रेफ़रेंस सिस्टम तक फीचर जियोमेट्री का रूपांतरण विफल रहा। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


