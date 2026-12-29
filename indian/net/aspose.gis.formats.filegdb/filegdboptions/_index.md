---
title: "क्लास FileGdbOptions"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.FileGdb.FileGdbOptions क्लास। FileGDB फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प"
type: docs
weight: 1860
url: /hi/net/aspose.gis.formats.filegdb/filegdboptions/
---
## FileGdbOptions class

FileGDB फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प।

```csharp
public sealed class FileGdbOptions : DriverOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [FileGdbOptions](filegdboptions/)() | नई इंस्टेंस बनाएं। |

## गुण

| नाम | विवरण |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में अनक्लोज़्ड LinearRing को बंद किया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [CoordinatePrecisionGrid](../../aspose.gis.formats.filegdb/filegdboptions/coordinateprecisiongrid/) { get; set; } | नए लेयर में उपयोग करने के लिए एक कोऑर्डिनेट प्रिसीजन ग्रिड। |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | निर्धारित करता है कि ज्योमेट्री के प्रत्येक सेगमेंट के मध्य में नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में निकट बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | `[`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [EnsureValidCoordinatesRange](../../aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/) { get; set; } | क्या निर्देशांकों को वैध रेंज में होना चाहिए। |
| [ExpectedGeometryType](../../aspose.gis.formats.filegdb/filegdboptions/expectedgeometrytype/) { get; set; } | लेयर के लिए अपेक्षित ज्योमेट्री प्रकार। यदि यह विकल्प सेट किया गया है तो हम केवल इस प्रकार की ज्योमेट्री जोड़ने की अनुमति देते हैं। |
| [GeometryFieldName](../../aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/) { get; set; } | ज्योमेट्री फ़ील्ड का नाम। |
| [HasM](../../aspose.gis.formats.filegdb/filegdboptions/hasm/) { get; set; } | क्या लेयर की ज्योमेट्री में 'm' निर्देशांक हो सकता है। डिफ़ॉल्ट रूप से यह सत्य है। |
| [HasZ](../../aspose.gis.formats.filegdb/filegdboptions/hasz/) { get; set; } | क्या लेयर की ज्योमेट्री में 'z' निर्देशांक हो सकता है। डिफ़ॉल्ट रूप से यह सत्य है। |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | वक्र ज्योमेट्रीज़ को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता मान। |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो M निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [MTolerance](../../aspose.gis.formats.filegdb/filegdboptions/mtolerance/) { get; set; } | M स्नैपिंग सहनशीलता। |
| [ObjectIdFieldName](../../aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/) { get; set; } | ऑब्जेक्ट ID फ़ील्ड का नाम। |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में समान सेगमेंट पर स्थित बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | `[`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | निर्धारित करता है कि लेयर में जोड़ते समय ज्योमेट्रीज़ को मान्य किया जाना चाहिए या नहीं। यदि `true` सेट किया जाता है, तो प्रत्येक ज्योमेट्री के लेयर में जोड़ते समय [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) को कॉल किया जाता है, और यदि मान्यकरण विफल होता है ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false` है), तो [`GisException`](../../aspose.gis/gisexception/) फेंका जाता है। |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | निर्धारित करता है कि बहुभुज या मल्टीबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है या नहीं। डिफ़ॉल्ट `false` है। |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो X और Y निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [XYTolerance](../../aspose.gis.formats.filegdb/filegdboptions/xytolerance/) { get; set; } | X और Y स्नैपिंग सहनशीलता। |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो Z निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [ZTolerance](../../aspose.gis.formats.filegdb/filegdboptions/ztolerance/) { get; set; } | Z स्नैपिंग सहनशीलता। |

### साथ ही देखें

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


