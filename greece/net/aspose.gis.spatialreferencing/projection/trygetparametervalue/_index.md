---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Projection. Λαμβάνει την παράμετρο με το συγκεκριμένο όνομα αυτής της προβολής. Εάν δεν υπάρχει τέτοια παράμετρος, επιστρέφει null"
type: docs
weight: 60
url: /el/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Λαμβάνει την παράμετρο με το καθορισμένο όνομα αυτής της προβολής. Εάν δεν υπάρχει τέτοια παράμετρος - επιστρέφει `null`.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα παραμέτρου. |
| type | ParameterType | Τύπος παραμέτρου. Ορίζει τον παράγοντα μονάδας που θα εφαρμοστεί: εάν ο τύπος είναι Linear, τότε το [`LinearParametersUnit`](../linearparametersunit/) θα εφαρμοστεί και το αποτέλεσμα θα είναι σε μέτρα. εάν ο τύπος είναι Angular, τότε το [`AngularParametersUnit`](../angularparametersunit/) θα εφαρμοστεί και το αποτέλεσμα θα είναι σε ακτίνια. εάν ο τύπος είναι Other, η τιμή της παραμέτρου θα επιστραφεί όπως είναι. |

### Τιμή επιστροφής

Παράμετρος με το συγκεκριμένο όνομα ή `null` εάν δεν υπάρχει.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι null. |

### Δείτε επίσης

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


