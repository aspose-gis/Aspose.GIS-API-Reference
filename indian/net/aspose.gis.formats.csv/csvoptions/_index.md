---
title: "क्लास CsvOptions"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.Csv.CsvOptions क्लास। CSV फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प।"
type: docs
weight: 1700
url: /hi/net/aspose.gis.formats.csv/csvoptions/
---
## CsvOptions class

CSV फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प।

```csharp
public class CsvOptions : DriverOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [CsvOptions](csvoptions/)() | नई इंस्टेंस बनाएं। |

## गुण

| नाम | विवरण |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में अनक्लोज़्ड LinearRing को बंद किया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [ColumnM](../../aspose.gis.formats.csv/csvoptions/columnm/) { get; set; } | कॉलम का वह नाम प्राप्त करता है या सेट करता है जिसमें M निर्देशांक मान होता है। डिफ़ॉल्ट `null` है। |
| [ColumnWkt](../../aspose.gis.formats.csv/csvoptions/columnwkt/) { get; set; } | ज्यामिति को दर्शाने के लिए Well-Known Text रखने वाले कॉलम का नाम प्राप्त करता है या सेट करता है। डिफ़ॉल्ट `null` है। |
| [ColumnX](../../aspose.gis.formats.csv/csvoptions/columnx/) { get; set; } | कॉलम का वह नाम प्राप्त करता है या सेट करता है जिसमें X निर्देशांक मान होता है। डिफ़ॉल्ट `null` है। |
| [ColumnY](../../aspose.gis.formats.csv/csvoptions/columny/) { get; set; } | कॉलम का वह नाम प्राप्त करता है या सेट करता है जिसमें Y निर्देशांक मान होता है। डिफ़ॉल्ट `null` है। |
| [ColumnZ](../../aspose.gis.formats.csv/csvoptions/columnz/) { get; set; } | कॉलम का वह नाम प्राप्त करता है या सेट करता है जिसमें Z निर्देशांक मान होता है। डिफ़ॉल्ट `null` है। |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | निर्धारित करता है कि ज्योमेट्री के प्रत्येक सेगमेंट के मध्य में नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में निकट बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | `[`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [Delimiter](../../aspose.gis.formats.csv/csvoptions/delimiter/) { get; set; } | मानों को अलग करने के लिए उपयोग किए जाने वाले विभाजक के रूप में प्रयुक्त अक्षर प्राप्त करता है या सेट करता है। डिफ़ॉल्ट ',' है। |
| [DoubleQuoteEscape](../../aspose.gis.formats.csv/csvoptions/doublequoteescape/) { get; set; } | डबल कोट्स के लिए एस्केप अक्षर के रूप में प्रयुक्त अक्षर प्राप्त करता है या सेट करता है। डिफ़ॉल्ट '\\"' है। |
| [HasAttributeNames](../../aspose.gis.formats.csv/csvoptions/hasattributenames/) { get; set; } | निर्धारित करता है कि क्या गुणनामों वाली हेडर पंक्ति मौजूद है। डिफ़ॉल्ट `true` है। |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | वक्र ज्योमेट्रीज़ को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता मान। |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो M निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में समान सेगमेंट पर स्थित बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | `[`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [StartLineNumber](../../aspose.gis.formats.csv/csvoptions/startlinenumber/) { get; set; } | डेटा पढ़ते समय पहली पंक्ति के शून्य-आधारित क्रमांक को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट 0 है। |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | निर्धारित करता है कि लेयर में जोड़ते समय ज्योमेट्रीज़ को मान्य किया जाना चाहिए या नहीं। यदि `true` सेट किया जाता है, तो प्रत्येक ज्योमेट्री के लेयर में जोड़ते समय [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) को कॉल किया जाता है, और यदि मान्यकरण विफल होता है ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false` है), तो [`GisException`](../../aspose.gis/gisexception/) फेंका जाता है। |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | निर्धारित करता है कि बहुभुज या मल्टीबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है या नहीं। डिफ़ॉल्ट `false` है। |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो X और Y निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो Z निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |

### साथ ही देखें

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Csv](../../aspose.gis.formats.csv/)
* assembly [Aspose.GIS](../../)


