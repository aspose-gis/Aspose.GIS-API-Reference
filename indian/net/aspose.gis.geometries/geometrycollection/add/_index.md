---
title: "GeometryCollection.Add"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeometryCollection मेथड। निर्दिष्ट ज्यामिति को संग्रह में जोड़ता है"
type: docs
weight: 110
url: /hi/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

निर्दिष्ट ज्यामिति को संग्रह में जोड़ता है।

```csharp
public void Add(IGeometry geometry)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ज्यामिति | IGeometry | जोड़ने के लिए ज्यामिति। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | यह संग्रह इस प्रकार की ज्यामितियों को स्वीकार नहीं करता। |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) इस ज्यामिति का और [`SpatialReferenceSystem`](../spatialreferencesystem/) तर्क का दोनों `null` नहीं हैं और एक दूसरे के बराबर नहीं हैं।` |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


