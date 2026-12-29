---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystem मेथड। कस्टम पैरामीटर से प्रोजेक्टेड SRS बनाएं"
type: docs
weight: 380
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

कस्टम पैरामीटरों से प्रोजेक्टेड SRS बनाएं।

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पैरामीटर | ProjectedSpatialReferenceSystemParameters | बनाने के लिए पैरामीटर। |
| पहचानकर्ता | पहचानकर्ता | पहचानकर्ता, जिसे SRS से जोड़ा जाएगा। पहचानकर्ता को जोड़ने से अन्य SRS पैरामीटर नहीं बदलेंगे। यह आपके ऊपर है कि पहचानकर्ता और SRS पैरामीटर की संगतता सुनिश्चित करें। |

### रिटर्न वैल्यू

नया प्रोजेक्टेड SRS।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | पैरामीटर में बेस SRS `null` है। पैरामीटर में प्रोजेक्शन मेथड `null` है। |

### साथ ही देखें

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


