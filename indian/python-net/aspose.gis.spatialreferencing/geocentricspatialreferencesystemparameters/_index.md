---
title: "GeocentricSpatialReferenceSystemParameters क्लास"
type: docs
weight: 60
url: /hi/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/
---

**Summary:** Parameters to create geocentric SRS.<br/>            Parameters have reasonable defaults, so you will have to assign only some of them.<br/>            If you assign <see langword="null" /> to any parameter, a default value will be used.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.GeocentricSpatialReferenceSystemParameters

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [GeocentricSpatialReferenceSystemParameters()](#GeocentricSpatialReferenceSystemParameters__1) | GeocentricSpatialReferenceSystemParameters क्लास का नया उदाहरण आरंभ करता है। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| axises_order | [GeocentricAxisesOrder](/psd/python-net/aspose.gis.spatialreferencing/geocentricaxisesorder) | r/w | अक्षों का क्रम। डिफ़ॉल्ट रूप से [GeocentricAxisesOrder.XYZ](/psd/python-net/aspose.gis.spatialreferencing/geocentricaxisesorder/) होता है। |
| datum | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r/w | जियोसेंट्रिक SRS का डेटम। डिफ़ॉल्ट है [GeographicDatum.wgs84](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum/)। |
| linear_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r/w | इस SRS में उपयोग किए जाने वाले इकाइयाँ। डिफ़ॉल्ट रूप से [Unit.meter](/psd/python-net/aspose.gis.spatialreferencing/unit/) होता है। |
| नाम | स्ट्रिंग | r/w | जियोसेंट्रिक SRS का नाम। डिफ़ॉल्ट "Unnamed" है। |
| prime_meridian | [PrimeMeridian](/psd/python-net/aspose.gis.spatialreferencing/primemeridian) | r/w | इस SRS का प्राइम मेरिडियन। डिफ़ॉल्ट है [PrimeMeridian.greenwich](/psd/python-net/aspose.gis.spatialreferencing/primemeridian/)। |
| x_axis | [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | r/w | जियोसेंट्रिक SRS का वह अक्ष जो 'X' आयाम को वर्णित करता है (अक्ष जो प्राइम मेरिडियन की ओर संकेत करता है)। |
| y_axis | [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | r/w | जियोसेंट्रिक SRS का वह अक्ष जो 'Y' आयाम को वर्णित करता है (अक्ष जो विषुवत प्लेन पर X अक्ष के बाएँ या दाएँ ओर संकेत करता है)।<br/>            डिफ़ॉल्ट रूप से [AxisDirection.EAST](/psd/python-net/aspose.gis.spatialreferencing/axisdirection/) दिशा वाला अक्ष होता है। |
| z_axis | [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | r/w | जियोसेंट्रिक SRS का वह अक्ष जो 'Z' आयाम को वर्णित करता है (अक्ष जो उत्तर या दक्षिण ध्रुव की ओर संकेत करता है)।<br/>            डिफ़ॉल्ट रूप से [AxisDirection.NORTH](/psd/python-net/aspose.gis.spatialreferencing/axisdirection/) दिशा वाला अक्ष होता है। |


### Constructor: GeocentricSpatialReferenceSystemParameters() {#GeocentricSpatialReferenceSystemParameters__1}


```
 GeocentricSpatialReferenceSystemParameters() 
```

GeocentricSpatialReferenceSystemParameters क्लास का नया उदाहरण आरंभ करता है।

