---
title: "एनम SpatialReferenceSystemType"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. स्थानिक संदर्भ प्रणाली के प्रकार को दर्शाता है।"
type: docs
weight: 4720
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

स्पेशियल रेफ़रेंस सिस्टम के प्रकार को दर्शाता है।

```csharp
public enum SpatialReferenceSystemType
```

### मान

| नाम | मान | विवरण |
| --- | --- | --- |
| Unknown | `0` | डिफ़ॉल्ट मान। इसे [`Type`](../spatialreferencesystem/type/) से लौटाया जा सकता है यदि यह एक अवैध संयोजन वाले अंतर्निहित SRSs के साथ संयुक्त SRS है। देखें [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | भौगोलिक SRS कोणीय देशांतर और कोणीय अक्षांश पर आधारित है। भौगोलिक SRS को [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) में [`AsGeographic`](../spatialreferencesystem/asgeographic/) मेथड के माध्यम से परिवर्तित किया जा सकता है। |
| Geocentric | `2` | भू-केंद्रीय SRS पृथ्वी के केंद्र पर मूल बिंदु के साथ त्रि-आयामी कार्टेशियन SRS है। भू-केंद्रीय SRS को [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) में [`AsGeographic`](../spatialreferencesystem/asgeocentric/) मेथड के माध्यम से परिवर्तित किया जा सकता है। |
| Projected | `3` | प्रोजेक्टेड SRS रैखिक X और रैखिक Y पर आधारित है। यह एक भौगोलिक SRS पर प्रोजेक्शन लागू करने का परिणाम है। प्रोजेक्टेड SRS को [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) में [`AsProjected`](../spatialreferencesystem/asprojected/) मेथड के माध्यम से परिवर्तित किया जा सकता है। |
| Vertical | `4` | वर्टिकल SRS रैखिक ऊँचाई निर्देशांक का वर्णन करता है। वर्टिकल SRS को [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) में [`AsVertical`](../spatialreferencesystem/asvertical/) मेथड के माध्यम से परिवर्तित किया जा सकता है। |
| Local | `5` | लोकल SRS निर्देशांक को किसी वस्तु से जोड़ता है, अन्यथा पृथ्वी से। लोकल SRS को [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) में [`AsLocal`](../spatialreferencesystem/aslocal/) मेथड के माध्यम से परिवर्तित किया जा सकता है। |

### साथ ही देखें

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


