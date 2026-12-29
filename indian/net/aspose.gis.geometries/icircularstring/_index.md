---
title: "इंटरफ़ेस ICircularString"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Geometries.ICircularString इंटरफ़ेस। बिंदुओं के बीच वृत्तीय इंटरपोलेशन वाला बहु‑वर्टेक्स कर्व।"
type: docs
weight: 2740
url: /hi/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

बिंदुओं के बीच वृत्तीय इंटरपोलेशन के साथ एक मल्टी-वर्टेक्स कर्व।

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | इस ज्यामिति की एक संपादन योग्य प्रति प्राप्त करता है। |

## टिप्पणियाँ

`CircularString` एक या अधिक वृत्तीय चाप खंडों से बना होता है जो अंत‑से‑अंत जुड़े होते हैं। पहले तीन बिंदु पहले खंड को परिभाषित करते हैं। पहला बिंदु चाप का प्रारंभ बिंदु होता है। दूसरा बिंदु चाप पर कोई भी मध्य बिंदु होता है, जो प्रारंभ या अंत बिंदु नहीं होता। तीसरा बिंदु चाप का अंत बिंदु होता है। बाद के चाप केवल उनके मध्य और अंत बिंदुओं द्वारा परिभाषित होते हैं, क्योंकि प्रारंभ बिंदु स्वचालित रूप से पिछले खंड के अंत बिंदु के रूप में माना जाता है।

### साथ ही देखें

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


