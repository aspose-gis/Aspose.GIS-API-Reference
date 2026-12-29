---
title: "क्लास MultiStreamPath"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.MultiStreamPath क्लास। यह क्लास उन स्वरूपों के साथ काम करती है जिनमें कई फ़ाइलें होती हैं।"
type: docs
weight: 3430
url: /hi/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

यह क्लास उन फ़ॉर्मेट्स के साथ काम करता है जिनमें कई फ़ाइलें होती हैं।

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | `MultiStreamPath` का एक उदाहरण बनाएं। |

## गुण

| नाम | विवरण |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | `AbstractPath` के स्थान का स्ट्रिंग प्रतिनिधित्व प्राप्त करता है। |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | डायरेक्टरी स्तरों को अलग करने के लिए उपयोग किया गया विभाजक अक्षर प्राप्त करता है, जो [`Location`](./location/) स्ट्रिंग का है। |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | फ़ाइलनामों से मैप किए गए वास्तविक स्ट्रीम्स का एक सेट। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | इस [`AbstractPath`](../abstractpath/) को निर्दिष्ट पाथ घटकों के साथ संयोजित करता है। |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | इस पाथ द्वारा इंगित फ़ाइल को हटाता है। |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | ऑब्जेक्ट और उसकी सामग्री को नष्ट करें। |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | इस [`AbstractPath`](../abstractpath/) का एक्सटेंशन लौटाता है। |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | इस [`AbstractPath`](../abstractpath/) का फ़ाइल नाम और एक्सटेंशन लौटाता है। |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | इस [`AbstractPath`](../abstractpath/) का फ़ाइल नाम एक्सटेंशन के बिना लौटाता है। |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | एक मान प्राप्त करता है जो दर्शाता है कि यह पथ किसी मौजूदा फ़ाइल की ओर इशारा करता है जिसे पढ़ने के लिए खोला जा सकता है। |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | यदि यह एक निर्देशिका है, तो इस `AbstractPath` के भीतर स्थित पथों को लौटाता है। |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | डेटा तक पहुँचने के लिए एक पथ के रूप में खुले स्ट्रीमिंग मल्टी‑फ़ाइल फ़ॉर्मेट्स का एक सेट सारांशित करता है। |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | फ़ाइल एक्सटेंशन को निर्दिष्ट मान में बदलकर एक नया [`AbstractPath`](../abstractpath/) लौटाता है। |

### साथ ही देखें

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


