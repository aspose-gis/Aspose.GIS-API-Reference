---
title: "वर्ग GpxOptions"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.Gpx.GpxOptions वर्ग। GPX फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प।"
type: docs
weight: 1980
url: /hi/net/aspose.gis.formats.gpx/gpxoptions/
---
## GpxOptions class

GPX फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प।

```csharp
public class GpxOptions : DriverOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [GpxOptions](gpxoptions/)() | नई इंस्टेंस बनाएं। |

## गुण

| नाम | विवरण |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में अनक्लोज़्ड LinearRing को बंद किया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | निर्धारित करता है कि ज्योमेट्री के प्रत्येक सेगमेंट के मध्य में नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में निकट बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | `[`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | वक्र ज्योमेट्रीज़ को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता मान। |
| [MAttribute](../../aspose.gis.formats.gpx/gpxoptions/mattribute/) { get; set; } | निर्धारित करता है कि कौन सा GPX एट्रिब्यूट वेपॉइंट्स, रूट पॉइंट्स और ट्रैक पॉइंट्स के 'M' निर्देशांक के रूप में निर्यात किया जाएगा। व्यवहार [`ZAttribute`](./zattribute/) के समान है, डिफ़ॉल्ट `null` है। |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो M निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [NestedAttributeSeparator](../../aspose.gis.formats.gpx/gpxoptions/nestedattributeseparator/) { get; } | नेस्टेड एट्रिब्यूट नाम और उसके इंडेक्स को अलग करने के लिए एक स्ट्रिंग। डिफ़ॉल्ट डबल अंडरस्कोर \"__\" है। |
| [ReadNestedAttributes](../../aspose.gis.formats.gpx/gpxoptions/readnestedattributes/) { get; set; } | निर्धारित करता है कि GPX पॉइंट्स, जैसे 'trkpt' और 'rtept', में आंतरिक एट्रिब्यूट्स हैं या नहीं और उन्हें पढ़ा जाना चाहिए या नहीं। डिफ़ॉल्ट `false` है। |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में समान सेगमेंट पर स्थित बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | `[`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | निर्धारित करता है कि लेयर में जोड़ते समय ज्योमेट्रीज़ को मान्य किया जाना चाहिए या नहीं। यदि `true` सेट किया जाता है, तो प्रत्येक ज्योमेट्री के लेयर में जोड़ते समय [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) को कॉल किया जाता है, और यदि मान्यकरण विफल होता है ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false` है), तो [`GisException`](../../aspose.gis/gisexception/) फेंका जाता है। |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | निर्धारित करता है कि बहुभुज या मल्टीबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है या नहीं। डिफ़ॉल्ट `false` है। |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो X और Y निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [ZAttribute](../../aspose.gis.formats.gpx/gpxoptions/zattribute/) { get; set; } | निर्धारित करता है कि कौन सा GPX एट्रिब्यूट वेपॉइंट्स, रूट पॉइंट्स और ट्रैक पॉइंट्स के 'Z' निर्देशांक के रूप में निर्यात किया जाएगा। यदि `null` है - कोई एट्रिब्यूट 'Z' निर्देशांक के रूप में निर्यात नहीं होगा। डिफ़ॉल्ट \"ele\" है। संभावित मान सभी GPX XML एट्रिब्यूट्स के नाम हैं जिन्हें डबल के रूप में प्रस्तुत किया जा सकता है (उदाहरण के लिए \"speed\", \"magvar\", \"geoidheight\" आदि)। |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो Z निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |

### साथ ही देखें

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gpx](../../aspose.gis.formats.gpx/)
* assembly [Aspose.GIS](../../)


