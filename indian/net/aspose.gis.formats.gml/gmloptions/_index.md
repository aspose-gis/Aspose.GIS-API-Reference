---
title: "क्लास GmlOptions"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.Gml.GmlOptions क्लास। GML फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प"
type: docs
weight: 1960
url: /hi/net/aspose.gis.formats.gml/gmloptions/
---
## GmlOptions class

GML फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प।

```csharp
public class GmlOptions : DriverOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [GmlOptions](gmloptions/)() | नई इंस्टेंस बनाएं। |

## गुण

| नाम | विवरण |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में अनक्लोज़्ड LinearRing को बंद किया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | निर्धारित करता है कि ज्योमेट्री के प्रत्येक सेगमेंट के मध्य में नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में निकट बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | `[`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | वक्र ज्योमेट्रीज़ को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता मान। |
| [LoadSchemasFromInternet](../../aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/) { get; set; } | निर्धारित करता है कि Aspose.GIS को इंटरनेट से XML स्कीमा लोड करने की अनुमति है या नहीं। यदि इसे `false` सेट किया जाता है, तो 'file://' से शुरू न होने वाले पूर्ण URI वाले स्कीमा लोड नहीं होंगे। डिफ़ॉल्ट `false` है। |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो M निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [NestedPropertiesSeparator](../../aspose.gis.formats.gml/gmloptions/nestedpropertiesseparator/) { get; set; } | एक स्ट्रिंग प्राप्त करता है या सेट करता है जिसका उपयोग नेस्टेड एट्रिब्यूट्स के घटकों को अलग करने के लिए किया जाता है। डिफ़ॉल्ट \"_\" है। |
| [RestoreSchema](../../aspose.gis.formats.gml/gmloptions/restoreschema/) { get; set; } | निर्धारित करता है कि Aspose.GIS को ऐसे Gml फ़ाइल में एट्रिब्यूट पार्स करने की अनुमति है जिसमें XML स्कीमा अनुपलब्ध या लोड नहीं हो सकता। यदि इसे `true` सेट किया जाता है, तो Aspose.GIS रीडर को XML स्कीमा की आवश्यकता नहीं होगी। डिफ़ॉल्ट `false` है। |
| [SchemaLocation](../../aspose.gis.formats.gml/gmloptions/schemalocation/) { get; set; } | स्पेस द्वारा अलग की गई URI जोड़ों की सूची। प्रत्येक जोड़े में पहला URI नेमस्पेस का URI है, दूसरा URI नेमस्पेस के XML स्कीमा का पथ है। यदि इसे `null` सेट किया जाता है, तो [`GmlDriver`](../gmldriver/) दस्तावेज़ के रूट एलिमेंट से schemaLocation पढ़ने का प्रयास करेगा। डिफ़ॉल्ट `null` है। |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में समान सेगमेंट पर स्थित बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | `[`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | निर्धारित करता है कि लेयर में जोड़ते समय ज्योमेट्रीज़ को मान्य किया जाना चाहिए या नहीं। यदि `true` सेट किया जाता है, तो प्रत्येक ज्योमेट्री के लेयर में जोड़ते समय [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) को कॉल किया जाता है, और यदि मान्यकरण विफल होता है ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false` है), तो [`GisException`](../../aspose.gis/gisexception/) फेंका जाता है। |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | निर्धारित करता है कि बहुभुज या मल्टीबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है या नहीं। डिफ़ॉल्ट `false` है। |
| [XmlResolver](../../aspose.gis.formats.gml/gmloptions/xmlresolver/) { get; set; } | एक [`XmlResolver`](./xmlresolver/) जिसका उपयोग बाहरी संसाधनों को हल करने के लिए किया जाता है। डिफ़ॉल्ट XmlUrlResolver है। |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो X और Y निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो Z निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |

### साथ ही देखें

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gml](../../aspose.gis.formats.gml/)
* assembly [Aspose.GIS](../../)


