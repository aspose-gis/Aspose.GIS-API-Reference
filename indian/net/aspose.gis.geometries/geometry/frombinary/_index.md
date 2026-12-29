---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry मेथड। अपने WellKnown Binary प्रतिनिधित्व से एक ज्योमेट्री बनाता है"
type: docs
weight: 470
url: /hi/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

एक जियोमेट्री को उसके Well-Known Binary प्रतिनिधित्व से बनाता है।

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| wkb | Byte[] | ज्योमेट्री का Well-Known Binary प्रतिनिधित्व। |

### रिटर्न वैल्यू

तर्क द्वारा दर्शाई गई एक ज्यामिति।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | तर्क null है। |
| NotSupportedException | तर्क एक असमर्थित प्रकार की ज्यामिति को दर्शाता है। |
| FormatException | आर्ग्यूमेंट वैध Well-Known Binary नहीं है। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

एक जियोमेट्री को उसके Well-Known Binary प्रतिनिधित्व से बनाता है।

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| wkb | Byte[] | ज्योमेट्री का Well-Known Binary प्रतिनिधित्व। |
| spatialReferenceSystem | SpatialReferenceSystem | ज्यामिति को सौंपा जाने वाला स्पैशियल रेफ़रेंस सिस्टम। |

### रिटर्न वैल्यू

तर्क द्वारा दर्शाई गई एक ज्यामिति।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | तर्क null है। |
| NotSupportedException | तर्क एक असमर्थित प्रकार की ज्यामिति को दर्शाता है। |
| FormatException | आर्ग्यूमेंट वैध Well-Known Binary नहीं है। |

## टिप्पणियाँ

यदि ज्योमेट्री के बाद अतिरिक्त बाइट्स हैं तो FormatException अपवाद फेंका जाता है।

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


