---
title: "क्लास AbstractPath"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.AbstractPath क्लास। एक AbstractPath वह बेस क्लास है जो उन क्लासों के लिए है जो स्थानीय फ़ाइल सिस्टम, रिमोट फ़ाइल स्टोरेज या ZIP आर्काइव जैसी फ़ाइल सिस्टम के समान वातावरण में एक अद्वितीय स्थान निर्दिष्ट करती हैं।"
type: docs
weight: 10
url: /hi/net/aspose.gis/abstractpath/
---
## AbstractPath class

`AbstractPath` एक बेस क्लास है उन क्लासेस के लिए जो फ़ाइल सिस्टम के समान वातावरण में एक अद्वितीय स्थान निर्दिष्ट करती हैं, जैसे स्थानीय फ़ाइल सिस्टम, रिमोट फ़ाइल स्टोरेज या ज़िप आर्काइव, आदि।

```csharp
public abstract class AbstractPath
```

## गुण

| नाम | विवरण |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | `AbstractPath` के स्थान का स्ट्रिंग प्रतिनिधित्व प्राप्त करता है। |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | डायरेक्टरी स्तरों को अलग करने के लिए उपयोग किया गया विभाजक अक्षर प्राप्त करता है, जो [`Location`](./location/) स्ट्रिंग का है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | स्थानीय फ़ाइल सिस्टम पर एक स्थान का प्रतिनिधित्व करने वाला `AbstractPath` बनाता है। |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | `Stream` से `AbstractPath` बनाता है। |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | इस `AbstractPath` को निर्दिष्ट पाथ घटकों के साथ संयोजित करता है। |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | इस पाथ द्वारा इंगित फ़ाइल को हटाता है। |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | इस `AbstractPath` का एक्सटेंशन लौटाता है। |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | इस `AbstractPath` का फ़ाइल नाम और एक्सटेंशन लौटाता है। |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | इस `AbstractPath` का फ़ाइल नाम (बिना एक्सटेंशन के) लौटाता है। |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | एक मान प्राप्त करता है जो दर्शाता है कि यह पथ किसी मौजूदा फ़ाइल की ओर इशारा करता है जिसे पढ़ने के लिए खोला जा सकता है। |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | यदि यह एक निर्देशिका है, तो इस `AbstractPath` के भीतर स्थित पथों को लौटाता है। |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | इस `AbstractPath` को फ़ाइल के रूप में खोलता है। |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | फ़ाइल एक्सटेंशन को निर्दिष्ट मान में बदलकर नया `AbstractPath` लौटाता है। |

## टिप्पणियाँ

`AbstractPath` स्थानीय फ़ाइल सिस्टम, रिमोट फ़ाइल सिस्टम या Azure Blob स्टोरेज जैसी बाहरी स्टोरेज पर एक स्थान निर्दिष्ट कर सकता है, आदि। यह स्थान मौजूदा या गैर-मौजूद फ़ाइल-समतुल्य वस्तुओं, डायरेक्टरी-समतुल्य वस्तुओं की ओर संकेत कर सकता है, या उस पर्यावरण के अनुसार कोई अन्य अर्थ रख सकता है जिसमें यह स्थित है। उदाहरण के तौर पर, स्थानीय फ़ाइल सिस्टम पर एक स्थान का प्रतिनिधित्व करने वाला `AbstractPath` का उत्तराधिकारी मौजूदा फ़ाइल, डायरेक्टरी, या अभी तक न बनाई गई फ़ाइल सिस्टम की जगह की ओर संकेत कर सकता है। `Aspose.GIS` के लिए नया फ़ाइल‑सिस्टम‑समान स्टोरेज उपलब्ध कराने हेतु, इस क्लास को विरासत में लेना और इसके एब्स्ट्रैक्ट मेथड्स को लागू करना चाहिए।

### साथ ही देखें

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


