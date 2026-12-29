---
title: "क्लास CircularString"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Geometries.CircularString क्लास। बिंदुओं के बीच वृत्तीय इंटरपोलेशन के साथ एक बहु-वर्टेक्स वक्र"
type: docs
weight: 2660
url: /hi/net/aspose.gis.geometries/circularstring/
---
## CircularString class

बिंदुओं के बीच वृत्तीय इंटरपोलेशन के साथ एक मल्टी-वर्टेक्स कर्व।

```csharp
public class CircularString : Curve, ICircularString
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [CircularString](circularstring/#constructor)() | `CircularString` वर्ग का नया उदाहरण आरंभ करता है। |
| [CircularString](circularstring/#constructor_1)(ICircularString) | `CircularString` वर्ग का नया उदाहरण आरंभ करता है। |
| [CircularString](circularstring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | `CircularString` वर्ग का नया उदाहरण आरंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | इस [`Geometry`](../geometry/) के लिए समन्वय आयामों की संख्या प्राप्त करता है। |
| [Count](../../aspose.gis.geometries/circularstring/count/) { get; } | `CircularString` में बिंदुओं की संख्या प्राप्त करता है। |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | इस [`Geometry`](../geometry/) का टोपोलॉजिकल आयाम प्राप्त करता है। |
| override [EndPoint](../../aspose.gis.geometries/circularstring/endpoint/) { get; } | वक्र के अंत बिंदु की एक प्रति लौटाता है। |
| override [GeometryType](../../aspose.gis.geometries/circularstring/geometrytype/) { get; } | ज्यामिति का प्रकार प्राप्त करता है। |
| override [HasCurveGeometry](../../aspose.gis.geometries/circularstring/hascurvegeometry/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह ज्यामिति वक्र (रेखीय नहीं) ज्यामिति है या उसमें शामिल है। |
| [HasM](../../aspose.gis.geometries/circularstring/hasm/) { get; set; } | एक मान प्राप्त करता है जो यह दर्शाता है कि इस उदाहरण में M निर्देशांक है या नहीं। |
| [HasZ](../../aspose.gis.geometries/circularstring/hasz/) { get; set; } | एक मान प्राप्त करता है जो यह दर्शाता है कि इस उदाहरण में Z निर्देशांक है या नहीं। |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | वक्र बंद है या नहीं यह दर्शाने वाला मान प्राप्त करता है। वक्र तब बंद होता है जब उसका प्रारंभ बिंदु अंत बिंदु के बराबर हो। |
| override [IsEmpty](../../aspose.gis.geometries/circularstring/isempty/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह उदाहरण खाली है या नहीं। |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह उदाहरण SFA के दृष्टिकोण से सरल है या नहीं। |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि यह उदाहरण वैध है या नहीं। |
| [Item](../../aspose.gis.geometries/circularstring/item/) { get; set; } | निर्दिष्ट अनुक्रमांक पर [`IPoint`](../ipoint/) प्राप्त करता है या सेट करता है। |
| [SpatialReferenceSystem](../../aspose.gis.geometries/circularstring/spatialreferencesystem/) { get; set; } | इस उदाहरण का SpatialReferenceSystem प्राप्त करता है। यह गुण `null` हो सकता है, यदि SpatialReferenceSystem सेट नहीं है। नया SpatialReferenceSystem असाइन करने से कोई निर्देशांक रूपांतरण नहीं होगा, केवल संदर्भ बदल जाएगा। |
| override [StartPoint](../../aspose.gis.geometries/circularstring/startpoint/) { get; } | वक्र के प्रारंभ बिंदु की एक प्रति लौटाता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint)(IPoint) | सर्कुलर स्ट्रिंग के अंत में एक बिंदु जोड़ता है। |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_1)(double, double) | सर्कुलर स्ट्रिंग के अंत में एक बिंदु जोड़ता है। |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_2)(double, double, double) | सर्कुलर स्ट्रिंग के अंत में एक बिंदु जोड़ता है। |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_3)(double, double, double, double) | सर्कुलर स्ट्रिंग के अंत में एक बिंदु जोड़ता है। |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | इस ज्यामिति को उसके Well-Known Binary प्रतिनिधित्व में परिवर्तित करता है। |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | इस ज्यामिति को उसके Well-Known Binary प्रतिनिधित्व में परिवर्तित करता है। |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है। |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | इस ज्यामिति को उसके Well-Known Text प्रतिनिधित्व में परिवर्तित करता है। |
| override [Clone](../../aspose.gis.geometries/circularstring/clone/)() | इस उदाहरण की प्रतिलिपि बनाता है। |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति द्वारा कवर की गई है या नहीं। |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति को कवर करती है या नहीं। |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति क्रॉस करती हैं या नहीं। |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | इस ज्यामिति से निर्दिष्ट ज्यामिति को घटाता है। |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति से अलग है या नहीं। |
| [Equals](../../aspose.gis.geometries/circularstring/equals/#equals)(ICircularString) | संकेत करता है कि वर्तमान वस्तु समान प्रकार की किसी अन्य वस्तु के बराबर है या नहीं। |
| override [Equals](../../aspose.gis.geometries/circularstring/equals/#equals_1)(object) | निर्धारित करता है कि निर्दिष्ट वस्तु वर्तमान वस्तु के बराबर है या नहीं। |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | इस ज्यामिति का क्षेत्रफल गणना करता है। |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | इस ज्यामिति के चारों ओर एक बफ़र क्षेत्र गणना करता है। |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | इस ज्यामिति का केंद्रबिंदु गणना करता है। |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | इस ज्यामिति का कॉन्वेक्स हुल गणना करता है। |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच न्यूनतम दूरी गणना करता है। |
| [GetEnumerator](../../aspose.gis.geometries/circularstring/getenumerator/)() | एक इटरेटर लौटाता है जो संग्रह के माध्यम से पुनरावृति करता है। |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | इस ज्यामिति का बाउंडिंग विस्तार गणना करता है और लौटाता है। |
| override [GetHashCode](../../aspose.gis.geometries/circularstring/gethashcode/)() | डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है। |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | इस ज्यामिति की लंबाई गणना करता है। |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच प्रतिच्छेदन बनाता है। |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा को प्रतिच्छेद करती है या नहीं। |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति प्रतिच्छेद करते हैं या नहीं। |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के साथ ओवरलैप करती है या नहीं। |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | निर्धारित करता है कि इस ज्यामिति और निर्दिष्ट ज्यामिति का DE-9IM प्रतिच्छेदन मैट्रिक्स प्रदान किए गए पैटर्न से मेल खाता है या नहीं। |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | इस ज्यामिति की रेखाओं के रूप में प्रस्तुत बहुभुज प्राप्त करता है। |
| override [Reverse](../../aspose.gis.geometries/circularstring/reverse/)() | इस `CircularString` में बिंदुओं का क्रम उलटता है। |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | M निर्देशांक को निर्दिष्ट दशमलव अंकों की संख्या तक गोल करता है। |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | X और Y निर्देशांक को निर्दिष्ट दशमलव अंकों की संख्या तक गोल करता है। |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Z निर्देशांक को निर्दिष्ट दशमलव अंकों की संख्या तक गोल करता है। |
| override [SetEmpty](../../aspose.gis.geometries/circularstring/setempty/)() | इस [`Geometry`](../geometry/) को खाली बनाता है। |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति स्थानिक रूप से निर्दिष्ट ज्यामिति को समाहित करती है या नहीं। |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति स्थानिक रूप से निर्दिष्ट ज्यामिति के बराबर है या नहीं। |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच सममित अंतर बनाता है। |
| [ToEditable](../../aspose.gis.geometries/circularstring/toeditable/#toeditable)() | इस ज्यामिति की एक संपादन योग्य प्रति प्राप्त करता है। (3 विधियाँ) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | इस ज्यामिति की एक संपादन योग्य प्रति प्राप्त करता है। |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है। (2 विधियाँ) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है। (2 विधियाँ) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | इस ज्यामिति को Svg प्रतिनिधित्व में अनुवादित करता है। |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति स्पर्श करते हैं या नहीं। |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | इस ज्यामिति और निर्दिष्ट ज्यामिति को मिलाता है। |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट सीमा के भीतर है या नहीं। |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के भीतर है या नहीं। |
| [operator ==](../../aspose.gis.geometries/circularstring/op_equality/) | ऑपरेटर == को लागू करता है। |
| [operator !=](../../aspose.gis.geometries/circularstring/op_inequality/) | ऑपरेटर != को लागू करता है। |

## टिप्पणियाँ

`CircularString` एक या अधिक वृत्तीय चाप खंडों से बना होता है जो अंत‑से‑अंत जुड़े होते हैं। पहले तीन बिंदु पहले खंड को परिभाषित करते हैं। पहला बिंदु चाप का प्रारंभ बिंदु होता है। दूसरा बिंदु चाप पर कोई भी मध्य बिंदु होता है, जो प्रारंभ या अंत बिंदु नहीं होता। तीसरा बिंदु चाप का अंत बिंदु होता है। बाद के चाप केवल उनके मध्य और अंत बिंदुओं द्वारा परिभाषित होते हैं, क्योंकि प्रारंभ बिंदु स्वचालित रूप से पिछले खंड के अंत बिंदु के रूप में माना जाता है।

### साथ ही देखें

* class [Curve](../curve/)
* interface [ICircularString](../icircularstring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


