---
title: "क्लास LinearRing"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Geometries.LinearRing क्लास। एक LinearRing एक LineString है जो दोनों बंद और सरल है।"
type: docs
weight: 2910
url: /hi/net/aspose.gis.geometries/linearring/
---
## LinearRing class

एक `LinearRing` एक [`LineString`](../linestring/) है जो दोनों बंद और सरल है।

```csharp
public class LinearRing : LineString, ILinearRing
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [LinearRing](linearring/#constructor)() | `LinearRing` क्लास का नया उदाहरण प्रारंभ करता है। |
| [LinearRing](linearring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | `LinearRing` क्लास का नया उदाहरण प्रारंभ करता है। |
| [LinearRing](linearring/#constructor_1)(ILineString) | `LinearRing` क्लास का नया उदाहरण प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | इस [`Geometry`](../geometry/) के लिए समन्वय आयामों की संख्या प्राप्त करता है। |
| [Count](../../aspose.gis.geometries/linestring/count/) { get; } | [`LineString`](../linestring/) में बिंदुओं की संख्या प्राप्त करता है। |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | इस [`Geometry`](../geometry/) का टोपोलॉजिकल आयाम प्राप्त करता है। |
| override [EndPoint](../../aspose.gis.geometries/linestring/endpoint/) { get; } | वक्र के अंत बिंदु की एक प्रति लौटाता है। |
| override [GeometryType](../../aspose.gis.geometries/linearring/geometrytype/) { get; } | ज्यामिति का प्रकार प्राप्त करता है। |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह ज्यामिति वक्र (रेखीय नहीं) ज्यामिति है या उसमें शामिल है। |
| [HasM](../../aspose.gis.geometries/linestring/hasm/) { get; set; } | एक मान प्राप्त करता है जो यह दर्शाता है कि इस उदाहरण में M निर्देशांक है या नहीं। |
| [HasZ](../../aspose.gis.geometries/linestring/hasz/) { get; set; } | एक मान प्राप्त करता है जो यह दर्शाता है कि इस उदाहरण में Z निर्देशांक है या नहीं। |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | वक्र बंद है या नहीं यह दर्शाने वाला मान प्राप्त करता है। वक्र तब बंद होता है जब उसका प्रारंभ बिंदु अंत बिंदु के बराबर हो। |
| override [IsEmpty](../../aspose.gis.geometries/linestring/isempty/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह उदाहरण खाली है या नहीं। |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह उदाहरण SFA के दृष्टिकोण से सरल है या नहीं। |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह उदाहरण वैध है या नहीं। |
| [Item](../../aspose.gis.geometries/linestring/item/) { get; set; } | निर्दिष्ट अनुक्रमांक पर [`IPoint`](../ipoint/) प्राप्त करता है या सेट करता है। |
| [SpatialReferenceSystem](../../aspose.gis.geometries/linestring/spatialreferencesystem/) { get; set; } | इस उदाहरण का SpatialReferenceSystem प्राप्त करता है। यह गुण `null` हो सकता है, यदि SpatialReferenceSystem सेट नहीं है। नया SpatialReferenceSystem असाइन करने से कोई निर्देशांक रूपांतरण नहीं होगा, केवल संदर्भ बदल जाएगा। |
| override [StartPoint](../../aspose.gis.geometries/linestring/startpoint/) { get; } | वक्र के प्रारंभ बिंदु की एक प्रति लौटाता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(IPoint) | रेखा के अंत में एक बिंदु जोड़ता है। |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double) | रेखा के अंत में एक बिंदु जोड़ता है। |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double, double) | रेखा के अंत में एक बिंदु जोड़ता है। |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double, double, double) | रेखा के अंत में एक बिंदु जोड़ता है। |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | इस ज्यामिति को उसके Well-Known Binary प्रतिनिधित्व में परिवर्तित करता है। |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | इस ज्यामिति को उसके Well-Known Binary प्रतिनिधित्व में परिवर्तित करता है। |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| override [Clone](../../aspose.gis.geometries/linearring/clone/)() | इस उदाहरण की प्रतिलिपि बनाता है। |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति द्वारा कवर की गई है या नहीं। |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति को कवर करती है या नहीं। |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति क्रॉस करती हैं या नहीं। |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | इस ज्यामिति से निर्दिष्ट ज्यामिति को घटाता है। |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति से अलग है या नहीं। |
| [Equals](../../aspose.gis.geometries/linestring/equals/)(ILineString) | संकेत करता है कि वर्तमान वस्तु समान प्रकार की किसी अन्य वस्तु के बराबर है या नहीं। |
| override [Equals](../../aspose.gis.geometries/linestring/equals/)(object) | निर्धारित करता है कि निर्दिष्ट वस्तु वर्तमान वस्तु के बराबर है या नहीं। |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | इस ज्यामिति का क्षेत्रफल गणना करता है। |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | इस ज्यामिति के चारों ओर एक बफ़र क्षेत्र गणना करता है। |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | इस ज्यामिति का केंद्रबिंदु गणना करता है। |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | इस ज्यामिति का कॉन्वेक्स हुल गणना करता है। |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच न्यूनतम दूरी गणना करता है। |
| [GetEnumerator](../../aspose.gis.geometries/linestring/getenumerator/)() | एक इटरेटर लौटाता है जो संग्रह के माध्यम से पुनरावृति करता है। |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | इस ज्यामिति का बाउंडिंग विस्तार गणना करता है और लौटाता है। |
| override [GetHashCode](../../aspose.gis.geometries/linestring/gethashcode/)() | डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है। |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | इस ज्यामिति की लंबाई गणना करता है। |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच प्रतिच्छेदन बनाता है। |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा को प्रतिच्छेद करती है या नहीं। |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति प्रतिच्छेद करते हैं या नहीं। |
| [IsClockwise](../../aspose.gis.geometries/linearring/isclockwise/)() | निर्धारित करता है कि रिंग में घड़ी की दिशा में लपेट है या नहीं। |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के साथ ओवरलैप करती है या नहीं। |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | निर्धारित करता है कि इस ज्यामिति और निर्दिष्ट ज्यामिति का DE-9IM प्रतिच्छेदन मैट्रिक्स प्रदान किए गए पैटर्न से मेल खाता है या नहीं। |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | इस ज्यामिति की रेखाओं के रूप में प्रस्तुत बहुभुज प्राप्त करता है। |
| override [Reverse](../../aspose.gis.geometries/linestring/reverse/)() | इस [`LineString`](../linestring/) में बिंदुओं का क्रम उलटता है। |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | M निर्देशांक को निर्दिष्ट दशमलव अंकों की संख्या तक गोल करता है। |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | X और Y निर्देशांक को निर्दिष्ट दशमलव अंकों की संख्या तक गोल करता है। |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Z निर्देशांक को निर्दिष्ट दशमलव अंकों की संख्या तक गोल करता है। |
| override [SetEmpty](../../aspose.gis.geometries/linestring/setempty/)() | इस [`Geometry`](../geometry/) को खाली बनाता है। |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति स्थानिक रूप से निर्दिष्ट ज्यामिति को समाहित करती है या नहीं। |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति स्थानिक रूप से निर्दिष्ट ज्यामिति के बराबर है या नहीं। |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच सममित अंतर बनाता है। |
| [ToEditable](../../aspose.gis.geometries/linearring/toeditable/#toeditable_2)() | इस ज्यामिति की संपादन योग्य प्रति प्राप्त करता है। (4 विधियाँ) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | इस ज्यामिति की एक संपादन योग्य प्रति प्राप्त करता है। |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है। (2 विधियाँ) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है। (2 विधियाँ) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | इस ज्यामिति को Svg प्रतिनिधित्व में अनुवादित करता है। |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति स्पर्श करते हैं या नहीं। |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति को मिलाता है। |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा के भीतर है या नहीं। |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के भीतर है या नहीं। |

### साथ ही देखें

* class [LineString](../linestring/)
* interface [ILinearRing](../ilinearring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


