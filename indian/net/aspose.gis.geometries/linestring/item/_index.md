---
title: "LineString.Item"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "LineString property. निर्दिष्ट इंडेक्स पर IPoint को प्राप्त करता है या सेट करता है"
type: docs
weight: 80
url: /hi/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

निर्दिष्ट इंडेक्स पर [`IPoint`](../../ipoint/) को प्राप्त करता है या सेट करता है।

```csharp
public IPoint this[int index] { get; set; }
```

| पैरामीटर | विवरण |
| --- | --- |
| index | इंडेक्स। |

### Property Value

यह [`IPoint`](../../ipoint/)।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | इंडेक्स सीमा से बाहर है। |
| ArgumentNullException | मान `null` है। |
| ArgumentException | बिंदु खाली है। |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) इस ज्यामिति का और [`SpatialReferenceSystem`](../spatialreferencesystem/) तर्क का दोनों `null` नहीं हैं और एक दूसरे के बराबर नहीं हैं।` |

### साथ ही देखें

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


