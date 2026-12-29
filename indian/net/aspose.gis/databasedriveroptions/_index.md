---
title: "क्लास DatabaseDriverOptions"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.DatabaseDriverOptions class. DatabaseDriver के लिए विकल्प"
type: docs
weight: 1420
url: /hi/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

[`DatabaseDriver`](../databasedriver/) के लिए विकल्प।

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## गुण

| नाम | विवरण |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में अनक्लोज़्ड LinearRing को बंद किया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | निर्धारित करता है कि ज्योमेट्री के प्रत्येक सेगमेंट के मध्य में नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में निकट बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../driveroptions/deletenearpoints/) के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | वक्र ज्योमेट्रीज़ को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता मान। |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | `[`PrecisionModel`](../precisionmodel/)` वह मॉडल है जो M निर्देशांक पर लागू होगा जब ज्यामितियों को [`VectorLayer`](../vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../precisionmodel/exact/) है। |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में समान सेगमेंट पर स्थित बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../driveroptions/simplifysegments/) के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | निर्धारित करता है कि जब अज्ञात ज्यामितियों की SRS को डेटाबेस में लेयर में जोड़ते समय कैसे संभाला जाए। डिफ़ॉल्ट मान ThrowException है। |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | निर्धारित करता है कि लेयर में जोड़ते समय ज्यामितियों को सत्यापित किया जाना चाहिए या नहीं। यदि `true` सेट किया जाता है, तो प्रत्येक ज्यामिति के लिए लेयर में जोड़ते समय [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) को कॉल किया जाता है, और यदि सत्यापन विफल होता है ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false` है), तो [`GisException`](../gisexception/) फेंका जाता है। |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | निर्धारित करता है कि बहुभुज या मल्टीबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है या नहीं। डिफ़ॉल्ट `false` है। |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | `[`PrecisionModel`](../precisionmodel/)` वह मॉडल है जो X और Y निर्देशांक पर लागू होगा जब ज्यामितियों को [`VectorLayer`](../vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../precisionmodel/exact/) है। |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | `[`PrecisionModel`](../precisionmodel/)` वह मॉडल है जो Z निर्देशांक पर लागू होगा जब ज्यामितियों को [`VectorLayer`](../vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../precisionmodel/exact/) है। |

### साथ ही देखें

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


