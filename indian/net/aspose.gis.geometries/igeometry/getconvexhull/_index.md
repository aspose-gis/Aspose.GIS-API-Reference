---
title: "IGeometry.GetConvexHull"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry method. इस ज्यामिति का कॉन्वेक्स हुल गणना करता है"
type: docs
weight: 220
url: /hi/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

इस ज्यामिति का कॉन्वेक्स हुल गणना करता है।

```csharp
public IGeometry GetConvexHull()
```

### रिटर्न वैल्यू

एक ज्यामिति जो इस ज्यामिति का कॉन्वेक्स हुल दर्शाती है। यदि इस ज्यामिति में कोई बिंदु नहीं है तो परिणाम [`Null`](../../geometry/null/) होता है। यदि इसमें केवल एक बिंदु है तो परिणाम वह बिंदु होता है। यदि इसमें केवल दो बिंदु हैं तो परिणाम बिंदुओं के साथ [`ILineString`](../../ilinestring/) होता है। यदि इसमें तीन या अधिक बिंदु हैं तो परिणाम [`ILinearRing`](../../ilinearring/) होता है जो सभी ज्यामिति बिंदुओं के चारों ओर एक कॉन्वेक्स हुल दर्शाता है।

### साथ ही देखें

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


