---
title: "क्लास GeoJsonOptions"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.GeoJson.GeoJsonOptions क्लास। GeoJSON फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प"
type: docs
weight: 1900
url: /hi/net/aspose.gis.formats.geojson/geojsonoptions/
---
## GeoJsonOptions class

GeoJSON फ़ॉर्मेट के लिए ड्राइवर-विशिष्ट विकल्प।

```csharp
public class GeoJsonOptions : DriverOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [GeoJsonOptions](geojsonoptions/)() | नई इंस्टेंस बनाएं। |

## गुण

| नाम | विवरण |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.geojson/geojsonoptions/arrayasstring/) { get; set; } | क्या स्ट्रिंग, पूर्णांक या वास्तविक संख्याओं के JSon एरे को स्ट्रिंग के रूप में उजागर किया जाए। |
| [AttributesSkip](../../aspose.gis.formats.geojson/geojsonoptions/attributesskip/) { get; set; } | एट्रिब्यूट्स के अनुवाद को नियंत्रित करता है: हाँ - सभी एट्रिब्यूट्स को छोड़ें |
| [AutoId](../../aspose.gis.formats.geojson/geojsonoptions/autoid/) { get; set; } | आईडीज़ को स्वचालित रूप से उत्पन्न करें |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में अनक्लोज़्ड LinearRing को बंद किया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | निर्धारित करता है कि ज्योमेट्री के प्रत्येक सेगमेंट के मध्य में नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DateAsString](../../aspose.gis.formats.geojson/geojsonoptions/dateasstring/) { get; set; } | क्या JSon तिथि/समय/डेट-टाइम को स्ट्रिंग के रूप में उजागर किया जाए। |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में निकट बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | `[`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [Description](../../aspose.gis.formats.geojson/geojsonoptions/description/) { get; set; } | लेयर निर्माण के लिए फीचर कलेक्शन स्तर पर विवरण |
| [GeometryAsCollection](../../aspose.gis.formats.geojson/geojsonoptions/geometryascollection/) { get; set; } | ज्योमेट्रीज़ के अनुवाद को नियंत्रित करें: हाँ - ज्योमेट्रीज़ को GeometryCollection प्रकार से घेरें |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | वक्र ज्योमेट्रीज़ को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता मान। |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो M निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [Name](../../aspose.gis.formats.geojson/geojsonoptions/name/) { get; set; } | लेयर निर्माण के लिए फीचर कलेक्शन स्तर पर नाम |
| [NestedPropertiesSeparator](../../aspose.gis.formats.geojson/geojsonoptions/nestedpropertiesseparator/) { get; set; } | एक स्ट्रिंग प्राप्त करता है या सेट करता है जिसका उपयोग नेस्टेड एट्रिब्यूट्स के घटकों को अलग करने के लिए किया जाता है। डिफ़ॉल्ट \"_\" है। |
| [ReadBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/readboundingboxes/) { get; set; } | निर्धारित करता है कि क्या बाउंडिंग बॉक्स ('bbox') को 'bbox_0', 'bbox_1' आदि नाम वाले एट्रिब्यूट्स के रूप में पढ़ा जाना चाहिए। डिफ़ॉल्ट मान `false` है। [`NestedPropertiesSeparator`](./nestedpropertiesseparator/) स्ट्रिंग का उपयोग bbox_0, bbox_1,.. नामों में किया जाता है। |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | निर्धारित करता है कि प्रत्येक ज्योमेट्री में समान सेगमेंट पर स्थित बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट `false` है। |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | `[`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)` के लिए दूरी निर्धारित करता है। डिफ़ॉल्ट `0` है। |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | निर्धारित करता है कि लेयर में जोड़ते समय ज्योमेट्रीज़ को मान्य किया जाना चाहिए या नहीं। यदि `true` सेट किया जाता है, तो प्रत्येक ज्योमेट्री के लेयर में जोड़ते समय [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) को कॉल किया जाता है, और यदि मान्यकरण विफल होता है ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false` है), तो [`GisException`](../../aspose.gis/gisexception/) फेंका जाता है। |
| [WriteBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/writeboundingboxes/) { get; set; } | निर्धारित करता है कि क्या GeoJSON ऑब्जेक्ट्स में उनके ज्यामितियों के लिए कॉर्डिनेट रेंज की जानकारी शामिल होनी चाहिए। यदि `true` सेट किया जाता है, तो प्रत्येक ज्यामिति (नल नहीं) के लिए एक सदस्य "bbox" उत्पन्न किया जाता है जब उसे लेयर में जोड़ा जाता है। डिफ़ॉल्ट मान `false` है। |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | निर्धारित करता है कि बहुभुज या मल्टीबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है या नहीं। डिफ़ॉल्ट `false` है। |
| [WriteUnsetAttribute](../../aspose.gis.formats.geojson/geojsonoptions/writeunsetattribute/) { get; set; } | क्या अनसेट एट्रिब्यूट्स को 'null' मान जोड़कर लिखा जाए |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो X और Y निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | एक [`PrecisionModel`](../../aspose.gis/precisionmodel/) जो Z निर्देशांक पर लागू होगा जब ज्योमेट्रीज़ को [`VectorLayer`](../../aspose.gis/vectorlayer/) में जोड़ा जाता है या जब उन्हें [`VectorLayer`](../../aspose.gis/vectorlayer/) से पढ़ा जाता है। डिफ़ॉल्ट मान [`Exact`](../../aspose.gis/precisionmodel/exact/) है। |

### साथ ही देखें

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GeoJson](../../aspose.gis.formats.geojson/)
* assembly [Aspose.GIS](../../)


