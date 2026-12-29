---
title: "Projection.GetParameterValue"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Projection. Λαμβάνει την παράμετρο με το συγκεκριμένο όνομα αυτής της προβολής"
type: docs
weight: 40
url: /el/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Λαμβάνει την παράμετρο με το καθορισμένο όνομα αυτής της προβολής.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα παραμέτρου. |
| type | ParameterType | Τύπος παραμέτρου. Ορίζει τον παράγοντα μονάδας που θα εφαρμοστεί: εάν ο τύπος είναι Linear, τότε το [`LinearParametersUnit`](../linearparametersunit/) θα εφαρμοστεί και το αποτέλεσμα θα είναι σε μέτρα. εάν ο τύπος είναι Angular, τότε το [`AngularParametersUnit`](../angularparametersunit/) θα εφαρμοστεί και το αποτέλεσμα θα είναι σε ακτίνια. εάν ο τύπος είναι Other, η τιμή της παραμέτρου θα επιστραφεί όπως είναι. |

### Τιμή επιστροφής

Παράμετρος με το συγκεκριμένο όνομα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι null. |
| InvalidOperationException | Δεν υπάρχει παράμετρος με αυτό το όνομα. |

### Δείτε επίσης

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


