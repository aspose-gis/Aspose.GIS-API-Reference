---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystemTransformation मेथड। ज्योमेट्री को स्रोत स्पैशियल रेफ़रेंस सिस्टम से लक्ष्य स्पैशियल रेफ़रेंस सिस्टम में परिवर्तित करता है"
type: docs
weight: 40
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

भौमिति को स्रोत स्थानिक संदर्भ प्रणाली से लक्ष्य स्थानिक संदर्भ प्रणाली में परिवर्तित करता है।

```csharp
public Geometry Transform(IGeometry geometry)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ज्यामिति | IGeometry | परिवर्तित करने के लिए ज्योमेट्री। |

### रिटर्न वैल्यू

लक्ष्य स्पैशियल रेफ़रेंस सिस्टम में नई ज्योमेट्री।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | ज्योमेट्री `null` है। |
| ArgumentException | ज्योमेट्रीज़ [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) `null` नहीं हैं और [`Source`](../source/) के बराबर नहीं हैं |
| [TransformationException](../../transformationexception/) | परिवर्तन विफल रहा। |

### साथ ही देखें

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


