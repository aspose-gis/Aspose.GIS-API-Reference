---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "SpatialReferenceSystemTransformation μέθοδος. Μετατρέπει τη γεωμετρία από το πηγαίο σύστημα αναφοράς χώρου στο σύστημα αναφοράς χώρου-στόχο"
type: docs
weight: 40
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Μετατρέπει τη γεωμετρία από το σύστημα αναφοράς χώρου προέλευσης στο σύστημα αναφοράς χώρου προορισμού.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| γεωμετρία | IGeometry | Γεωμετρία προς μετασχηματισμό. |

### Τιμή επιστροφής

Νέα γεωμετρία στο σύστημα αναφοράς χώρου-στόχο.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η γεωμετρία είναι `null`. |
| ArgumentException | Οι γεωμετρίες [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) δεν είναι `null` και δεν είναι ισοδύναμες με [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | Ο μετασχηματισμός απέτυχε. |

### Δείτε επίσης

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


