---
title: "क्लास FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid क्लास। FileGDB लेयर के भीतर एक कोऑर्डिनेट प्रिसिजन ग्रिड।"
type: docs
weight: 1840
url: /hi/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

FileGDB लेयर के भीतर एक समन्वय सटीकता ग्रिड।

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | डिफ़ॉल्ट कंस्ट्रक्टर। |

## गुण

| नाम | विवरण |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | M कॉर्डिनेट की मूल स्थिति प्राप्त करता है या सेट करता है। यदि `null` सेट किया जाता है तो डिफ़ॉल्ट उपयोग किया जाता है। |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | M कॉर्डिनेट का स्केल प्राप्त करता है या सेट करता है। यदि `null` सेट किया जाता है तो डिफ़ॉल्ट उपयोग किया जाता है। |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | X निर्देशांक की मूल बिंदु को प्राप्त करता है या सेट करता है। यदि `null` सेट किया जाता है तो डिफ़ॉल्ट उपयोग किया जाता है। |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | X और Y निर्देशांकों के स्केल को प्राप्त करता है या सेट करता है। यदि `null` सेट किया जाता है तो डिफ़ॉल्ट उपयोग किया जाता है। |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Y निर्देशांक की मूल बिंदु को प्राप्त करता है या सेट करता है। यदि `null` सेट किया जाता है तो डिफ़ॉल्ट उपयोग किया जाता है। |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Z निर्देशांक की मूल बिंदु को प्राप्त करता है या सेट करता है। यदि `null` सेट किया जाता है तो डिफ़ॉल्ट उपयोग किया जाता है। |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Z निर्देशांक के स्केल को प्राप्त करता है या सेट करता है। यदि `null` सेट किया जाता है तो डिफ़ॉल्ट उपयोग किया जाता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | एक नया `FileGdbCoordinatePrecisionGrid` बनाता है जिससे आयत के भीतर सभी मान प्रतिनिधित्व योग्य हों। |

## टिप्पणियाँ

कोऑर्डिनेट प्रिसीजन ग्रिड फ़ाइलजीडीबी लेयर में निर्देशांकों के वैध डोमेन और रिज़ॉल्यूशन को परिभाषित करता है। मूल बिंदु स्थान में कोऑर्डिनेट प्रिसीजन ग्रिड का पथ निर्धारित करता है। स्केल रिज़ॉल्यूशन को निर्धारित करता है (जैसे स्केल बड़ा हो, मान अधिक सटीक लिखे जाते हैं)। प्रिसीजन ग्रिड निर्देशांकों के मानों की वैध रेंज को निर्दिष्ट करता है:

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

`[`VectorLayer`](../../aspose.gis/vectorlayer/)` में प्रत्येक निर्देशांक इस रेंज के भीतर होना चाहिए। रेंज से बाहर के निर्देशांक बाद में पढ़ने में त्रुटियां पैदा कर सकते हैं और ArcGIS द्वारा गलत प्रोसेस किए जाएंगे। यदि आप कोई गुण निर्दिष्ट नहीं करते (उन्हें `null` रखें) तो डिफ़ॉल्ट मान उपयोग किए जाएंगे। डिफ़ॉल्ट मान `[`VectorLayer`](../../aspose.gis/vectorlayer/)` के `[`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)` पर निर्भर करते हैं। भौगोलिक `[`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)` के लिए डिफ़ॉल्ट हैं:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

प्रोजेक्टेड `[`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)` के लिए डिफ़ॉल्ट हैं:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

जहाँ `XYTolerance`, `ZTolerance` और `MTolerance` मान `[`FileGdbOptions`](../filegdboptions/)` से प्राप्त होते हैं।

### साथ ही देखें

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


