---
title: "Geometry.FromText"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry मेथड। उसकी WellKnown Text प्रतिनिधित्व से एक ज्यामिति बनाता है।"
type: docs
weight: 480
url: /hi/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

एक जियोमेट्री को उसके Well-Known Text प्रतिनिधित्व से बनाता है।

```csharp
public static IGeometry FromText(string wkt)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| wkt | String | ज्यामिति का Well-Known Text प्रतिनिधित्व। |

### रिटर्न वैल्यू

तर्क द्वारा दर्शाई गई एक ज्यामिति।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | तर्क null है। |
| NotSupportedException | तर्क एक असमर्थित प्रकार की ज्यामिति को दर्शाता है। |
| FormatException | तर्क एक वैध Well-Known Text नहीं है। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

एक जियोमेट्री को उसके Well-Known Text प्रतिनिधित्व से बनाता है।

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| wkt | String | ज्यामिति का Well-Known Text प्रतिनिधित्व। |
| spatialReferenceSystem | SpatialReferenceSystem | ज्यामिति को सौंपा जाने वाला स्पैशियल रेफ़रेंस सिस्टम। |

### रिटर्न वैल्यू

तर्क द्वारा दर्शाई गई एक ज्यामिति।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | तर्क null है। |
| NotSupportedException | तर्क एक असमर्थित प्रकार की ज्यामिति को दर्शाता है। |
| FormatException | तर्क एक वैध Well-Known Text नहीं है। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


