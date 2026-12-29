---
title: "इंटरफ़ेस IGeometry"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Geometries.IGeometry इंटरफ़ेस। जियोमेट्रीज़ पदानुक्रम की इंटरफ़ेस रूट क्लास"
type: docs
weight: 2780
url: /hi/net/aspose.gis.geometries/igeometry/
---
## IGeometry interface

Geometries पदानुक्रम का इंटरफ़ेस मूल वर्ग

```csharp
public interface IGeometry
```

## गुण

| नाम | विवरण |
| --- | --- |
| [Dimension](../../aspose.gis.geometries/igeometry/dimension/) { get; } | `IGeometry` की टोपोलॉजिकल आयाम प्राप्त करता है। यदि आयाम अज्ञात है (उदा. खाली GEOMETRYCOLLECTION के लिए) तो Point लौटाया जाता है। |
| [GeometryType](../../aspose.gis.geometries/igeometry/geometrytype/) { get; } | ज्यामिति का प्रकार प्राप्त करता है। |
| [HasCurveGeometry](../../aspose.gis.geometries/igeometry/hascurvegeometry/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह ज्यामिति वक्र (रेखीय नहीं) ज्यामिति है या उसमें शामिल है। |
| [HasM](../../aspose.gis.geometries/igeometry/hasm/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि इस उदाहरण में M निर्देशांक है या नहीं। |
| [HasZ](../../aspose.gis.geometries/igeometry/hasz/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि इस उदाहरण में Z निर्देशांक है या नहीं। |
| [IsEmpty](../../aspose.gis.geometries/igeometry/isempty/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह इंस्टेंस खाली है (खाली बिंदु सेट का प्रतिनिधित्व करता है)। |
| [IsSimple](../../aspose.gis.geometries/igeometry/issimple/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह उदाहरण SFA के दृष्टिकोण से सरल है या नहीं। |
| [IsValid](../../aspose.gis.geometries/igeometry/isvalid/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह उदाहरण वैध है या नहीं। |
| [SpatialReferenceSystem](../../aspose.gis.geometries/igeometry/spatialreferencesystem/) { get; } | इस इंस्टेंस का SpatialReferenceSystem प्राप्त करता है। यदि SpatialReferenceSystem अज्ञात है तो यह प्रॉपर्टी `null` हो सकती है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/igeometry/asbinary/#asbinary)() | इस ज्यामिति को उसके Well-Known Binary प्रतिनिधित्व में परिवर्तित करता है। |
| [AsBinary](../../aspose.gis.geometries/igeometry/asbinary/#asbinary_1)(WkbVariant) | इस ज्यामिति को उसके Well-Known Binary प्रतिनिधित्व में परिवर्तित करता है। |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage)(Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage_1)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage_2)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext)() | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext_1)(WktVariant) | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext_2)(WktVariant, NumericFormat) | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| [Clone](../../aspose.gis.geometries/igeometry/clone/)() | इस उदाहरण की प्रतिलिपि बनाता है। |
| [CoveredBy](../../aspose.gis.geometries/igeometry/coveredby/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति द्वारा कवर की गई है या नहीं। |
| [Covers](../../aspose.gis.geometries/igeometry/covers/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति को कवर करती है या नहीं। |
| [Crosses](../../aspose.gis.geometries/igeometry/crosses/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति क्रॉस करती हैं या नहीं। |
| [Difference](../../aspose.gis.geometries/igeometry/difference/)(IGeometry) | इस ज्यामिति से निर्दिष्ट ज्यामिति को घटाता है। |
| [Disjoint](../../aspose.gis.geometries/igeometry/disjoint/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति से अलग है या नहीं। |
| [GetArea](../../aspose.gis.geometries/igeometry/getarea/)() | इस ज्यामिति का क्षेत्रफल गणना करता है। |
| [GetBuffer](../../aspose.gis.geometries/igeometry/getbuffer/)(double, int) | इस ज्यामिति के चारों ओर एक बफ़र क्षेत्र गणना करता है। |
| [GetCentroid](../../aspose.gis.geometries/igeometry/getcentroid/)() | इस ज्यामिति का केंद्रबिंदु गणना करता है। |
| [GetConvexHull](../../aspose.gis.geometries/igeometry/getconvexhull/)() | इस ज्यामिति का कॉन्वेक्स हुल गणना करता है। |
| [GetDistanceTo](../../aspose.gis.geometries/igeometry/getdistanceto/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच न्यूनतम दूरी गणना करता है। |
| [GetExtent](../../aspose.gis.geometries/igeometry/getextent/)() | इस ज्यामिति का बाउंडिंग विस्तार गणना करता है और लौटाता है। |
| [GetLength](../../aspose.gis.geometries/igeometry/getlength/)() | इस ज्यामिति की लंबाई गणना करता है। |
| [Intersection](../../aspose.gis.geometries/igeometry/intersection/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच प्रतिच्छेदन बनाता है। |
| [Intersects](../../aspose.gis.geometries/igeometry/intersects/#intersects)(Extent) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा को प्रतिच्छेद करती है या नहीं। |
| [Intersects](../../aspose.gis.geometries/igeometry/intersects/#intersects_1)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति प्रतिच्छेद करते हैं या नहीं। |
| [Overlaps](../../aspose.gis.geometries/igeometry/overlaps/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के साथ ओवरलैप करती है या नहीं। |
| [Relate](../../aspose.gis.geometries/igeometry/relate/)(IGeometry, string) | निर्धारित करता है कि इस ज्यामिति और निर्दिष्ट ज्यामिति का DE-9IM प्रतिच्छेदन मैट्रिक्स प्रदान किए गए पैटर्न से मेल खाता है या नहीं। |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometry/replacepolygonsbylines/)() | इस ज्यामिति की रेखाओं के रूप में प्रस्तुत बहुभुज प्राप्त करता है। |
| [SpatiallyContains](../../aspose.gis.geometries/igeometry/spatiallycontains/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति स्थानिक रूप से निर्दिष्ट ज्यामिति को समाहित करती है या नहीं। |
| [SpatiallyEquals](../../aspose.gis.geometries/igeometry/spatiallyequals/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति स्थानिक रूप से निर्दिष्ट ज्यामिति के बराबर है या नहीं। |
| [SymDifference](../../aspose.gis.geometries/igeometry/symdifference/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच सममित अंतर बनाता है। |
| [ToEditable](../../aspose.gis.geometries/igeometry/toeditable/#toeditable)() | इस ज्यामिति की एक संपादन योग्य प्रति प्राप्त करता है। |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/igeometry/toeditable/#toeditable_1)() | इस ज्यामिति की एक संपादन योग्य प्रति प्राप्त करता है। |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometry/tolineargeometry/#tolineargeometry)() | डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है। |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometry/tolineargeometry/#tolineargeometry_1)(double) | निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है। |
| [Touches](../../aspose.gis.geometries/igeometry/touches/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति स्पर्श करते हैं या नहीं। |
| [Union](../../aspose.gis.geometries/igeometry/union/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति को मिलाता है। |
| [Within](../../aspose.gis.geometries/igeometry/within/#within)(Extent) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा के भीतर है या नहीं। |
| [Within](../../aspose.gis.geometries/igeometry/within/#within_1)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के भीतर है या नहीं। |

### साथ ही देखें

* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


