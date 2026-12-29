---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileGdbCoordinatePrecisionGrid मेथड। नया FileGdbCoordinatePrecisionGrid बनाता है जिससे आयत के भीतर सभी मान प्रतिनिधित्व योग्य हों"
type: docs
weight: 20
url: /hi/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

एक नया `FileGdbCoordinatePrecisionGrid` बनाता है जिससे आयत के भीतर सभी मान प्रतिनिधित्व योग्य हों।

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| p1 | IPoint | आयत का एक कोना। |
| p2 | IPoint | आयत का विपरीत कोना। *p1* के समान आयाम होना चाहिए। |

### रिटर्न वैल्यू

यह `FileGdbCoordinatePrecisionGrid` ऐसा है कि आयत के भीतर सभी मान प्रतिनिधित्व योग्य हों। आयत के बाहर के मान प्रतिनिधित्व योग्य नहीं होते, इसलिए FileGDB लेयर में लिखे जाने वाले सभी कॉर्डिनेट्स आयत के भीतर ही होने चाहिए।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | *p1* और *p2* एक वैध गैर-खाली आयत नहीं बनाते: *p1* या *p2* खाली है। *p1* के 'HasZ' फ़्लैग *p2* के 'HasZ' फ़्लैग के बराबर नहीं हैं। *p1* के 'HasM' फ़्लैग *p2* के 'HasM' फ़्लैग के बराबर नहीं हैं। *p1* का 'X' कॉर्डिनेट *p2* के 'X' कॉर्डिनेट के बराबर है। *p1* का 'Y' कॉर्डिनेट *p2* के 'Y' कॉर्डिनेट के बराबर है। *p1* का 'Z' कॉर्डिनेट *p2* के 'Z' कॉर्डिनेट के बराबर है। *p1* का 'M' कॉर्डिनेट *p2* के 'M' कॉर्डिनेट के बराबर है। कोई भी कॉर्डिनेट NaN या अनंत है। |

### साथ ही देखें

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


