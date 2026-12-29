---
title: "क्लास License"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.License क्लास। घटक को लाइसेंस करने के लिए मेथड्स प्रदान करता है।"
type: docs
weight: 3410
url: /hi/net/aspose.gis/license/
---
## License class

घटक को लाइसेंस करने के लिए मेथड्स प्रदान करता है।

```csharp
public class License
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [License](license/)() | इस क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense)(Stream) | घटक को लाइसेंस करता है। |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense_1)(string) | घटक को लाइसेंस करता है। |

## उदाहरण

इस उदाहरण में, घटक वाली फ़ोल्डर, कॉलिंग असेंबली वाली फ़ोल्डर, एंट्री असेंबली वाली फ़ोल्डर और फिर कॉलिंग असेंबली के एम्बेडेड रिसोर्सेज़ में MyLicense.lic नाम की लाइसेंस फ़ाइल खोजने का प्रयास किया जाएगा।

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

घटक जार फ़ाइल:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### साथ ही देखें

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


