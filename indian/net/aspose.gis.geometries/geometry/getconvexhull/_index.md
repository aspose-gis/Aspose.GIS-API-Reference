---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। इस ज्यामिति का कॉन्वेक्स हुल गणना करती है"
type: docs
weight: 230
url: /hi/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

इस ज्यामिति का कॉन्वेक्स हुल गणना करता है।

```csharp
public IGeometry GetConvexHull()
```

### रिटर्न वैल्यू

एक ज्यामिति जो इस ज्यामिति का कॉन्वेक्स हुल दर्शाती है। यदि इस ज्यामिति में कोई बिंदु नहीं है तो परिणाम [`Null`](../null/) होगा। यदि इसमें केवल एक बिंदु है तो परिणाम वह बिंदु होगा। यदि इसमें दो बिंदु हैं तो परिणाम [`ILineString`](../../ilinestring/) बिंदुओं के साथ होगा। यदि इसमें तीन या अधिक बिंदु हैं तो परिणाम [`ILinearRing`](../../ilinearring/) होगा जो सभी ज्यामितियों के बिंदुओं के चारों ओर कॉन्वेक्स हुल दर्शाता है।

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


