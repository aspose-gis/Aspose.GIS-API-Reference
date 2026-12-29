---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FeaturesSequence मेथड। विशेषताओं की क्रम को लेयर में सहेजता है"
type: docs
weight: 50
url: /hi/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

फ़ीचर अनुक्रम को लेयर में सहेजता है।

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| destinationPath | String | आउटपुट लेयर का पथ। |
| destinationDriver | FileDriver | आउटपुट लेयर के लिए फ़ॉर्मेट ड्राइवर। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | कोई भी तर्क `null` है। |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | स्रोत स्पैशियल रेफ़रेंस सिस्टम से लक्ष्य स्पैशियल रेफ़रेंस सिस्टम तक फीचर जियोमेट्री का रूपांतरण विफल रहा। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

फ़ीचर अनुक्रम को लेयर में सहेजता है।

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| destinationPath | AbstractPath | आउटपुट लेयर का पथ। |
| destinationDriver | FileDriver | आउटपुट लेयर के लिए फ़ॉर्मेट ड्राइवर। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | स्रोत स्पैशियल रेफ़रेंस सिस्टम से लक्ष्य स्पैशियल रेफ़रेंस सिस्टम तक फीचर जियोमेट्री का रूपांतरण विफल रहा। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

फ़ीचर अनुक्रम को लेयर में सहेजता है।

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| destinationPath | String | आउटपुट लेयर का पथ। |
| destinationDriver | FileDriver | आउटपुट लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| विकल्प | SavingOptions | सहेजने की प्रक्रिया के विकल्प। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | स्रोत स्पैशियल रेफ़रेंस सिस्टम से लक्ष्य स्पैशियल रेफ़रेंस सिस्टम तक फीचर जियोमेट्री का रूपांतरण विफल रहा। |
| NotSupportedException | *options* में निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम *destinationDriver* द्वारा समर्थित नहीं है। |

### साथ ही देखें

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

फ़ीचर अनुक्रम को लेयर में सहेजता है।

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| destinationPath | AbstractPath | आउटपुट लेयर का पथ। |
| destinationDriver | FileDriver | आउटपुट लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| विकल्प | SavingOptions | सहेजने की प्रक्रिया के विकल्प। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [GisException](../../gisexception/) | फ़ाइल से/फ़ाइल में फीचर पढ़ने या लिखने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | स्रोत स्पैशियल रेफ़रेंस सिस्टम से लक्ष्य स्पैशियल रेफ़रेंस सिस्टम तक फीचर जियोमेट्री का रूपांतरण विफल रहा। |
| NotSupportedException | *options* में निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम *destinationDriver* द्वारा समर्थित नहीं है। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


