---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "ProjectedSpatialReferenceSystemParameters method. Προσθέτει παράμετρο προβολής σε αυτό το SRS. Εάν μια παράμετρος με αυτό το όνομα έχει ήδη προστεθεί, την ενημερώνει."
type: docs
weight: 100
url: /el/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

Προσθέτει παράμετρο προβολής σε αυτό το SRS. Εάν υπάρχει ήδη παράμετρος με αυτό το όνομα, την ενημερώνει.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| parameterName | String | Όνομα της παραμέτρου προβολής. |
| value | Double | Τιμή της παραμέτρου. Η μονάδα της τιμής πρέπει να είναι σε [`LinearUnit`](../linearunit/) ή [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) του [`Base`](../base/). |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | *parameterName* είναι null. |

### Δείτε επίσης

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


