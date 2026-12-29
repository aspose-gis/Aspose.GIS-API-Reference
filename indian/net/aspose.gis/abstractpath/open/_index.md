---
title: "AbstractPath.Open"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "AbstractPath मेथड। इस AbstractPath को फ़ाइल के रूप में खोलता है।"
type: docs
weight: 120
url: /hi/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

इस `AbstractPath` को फ़ाइल के रूप में खोलता है।

```csharp
public abstract Stream Open(FileAccess access)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पहुंच | FileAccess | Stream पर किए जा सकने वाले संचालन के एक उपसमुच्चय को निर्दिष्ट करता है। |

### रिटर्न वैल्यू

निर्दिष्ट FileAccess के साथ खोला गया एक Stream।

## टिप्पणियाँ

यदि *access* में Write फ़्लैग सेट है, और फ़ाइल मौजूद नहीं है, तो एक इनहेरिटर को इसे बनाना चाहिए। `AbstractPath` को `Aspose.GIS` द्वारा कई बार खोला जा सकता है। यह आवश्यक है ताकि फ़ाइल को कई Stream के साथ स्वतंत्र रूप से पढ़ा जा सके। आपको परिणाम को कैश नहीं करना चाहिए बल्कि इस मेथड को प्रत्येक बार कॉल करने पर नया Stream लौटाना चाहिए।

### साथ ही देखें

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


