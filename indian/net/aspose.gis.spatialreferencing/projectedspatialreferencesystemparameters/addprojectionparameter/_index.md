---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "ProjectedSpatialReferenceSystemParameters मेथड। इस SRS में प्रोजेक्शन पैरामीटर जोड़ता है। यदि समान नाम का पैरामीटर पहले ही जोड़ा गया है तो उसे अपडेट करें।"
type: docs
weight: 100
url: /hi/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

इस SRS में प्रोजेक्शन पैरामीटर जोड़ता है। यदि ऐसे नाम का पैरामीटर पहले ही जोड़ा गया है - तो उसे अपडेट करें।

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| parameterName | String | प्रोजेक्शन पैरामीटर का नाम। |
| value | Double | पैरामीटर का मान। मान की इकाई [`LinearUnit`](../linearunit/) या [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) में होनी चाहिए, जो [`Base`](../base/) की हो। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | *parameterName* null है। |

### साथ ही देखें

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


