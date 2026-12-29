---
title: "Feature.CopyValues"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Feature मेथड। किसी अन्य फीचर से विशेषताओं के मानों की प्रतिलिपि बनाता है"
type: docs
weight: 20
url: /hi/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

दूसरे फीचर से गुणों के मानों की प्रतिलिपि बनाता है।

```csharp
public void CopyValues(Feature inputFeature)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| inputFeature | Feature | मानों को कॉपी करने के लिए फीचर। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | इस लेयर में इस नाम वाला एट्रिब्यूट मौजूद नहीं है। |
| InvalidOperationException | एट्रिब्यूट लॉक नहीं है। |
| InvalidOperationException | इनपुट मान null है और इस फीचर में विशेषता null नहीं हो सकती। |
| [GisException](../../gisexception/) | एक विशेषता का नाम समान है लेकिन फीचर्स में डेटा प्रकार अलग हैं। |

## टिप्पणियाँ

यह मेथड केवल समान नाम वाली विशेषताओं की प्रतिलिपि बनाता है।

### साथ ही देखें

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


