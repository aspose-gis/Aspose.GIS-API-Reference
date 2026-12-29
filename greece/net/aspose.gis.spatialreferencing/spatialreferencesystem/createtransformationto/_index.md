---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "SpatialReferenceSystem μέθοδος. Δημιουργεί μετασχηματισμό από αυτό το SpatialReferenceSystem σε άλλο SpatialReferenceSystem"
type: docs
weight: 180
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Δημιουργεί μετασχηματισμό από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Άλλο `SpatialReferenceSystem`. |

### Τιμή επιστροφής

Μετασχηματισμός από αυτό το `SpatialReferenceSystem` σε άλλο `SpatialReferenceSystem`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NotSupportedException | Ο μετασχηματισμός μεταξύ αυτού του `SpatialReferenceSystem` και του ορίσματος δεν υποστηρίζεται. Αυτό μπορεί να συμβεί επειδή μία από τις προβολές δεν υποστηρίζεται, ή ένα από τα συστήματα είναι [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) ή [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/). |
| [TransformationException](../../transformationexception/) | Απέτυχε η δημιουργία του μετασχηματισμού λόγω λανθασμένων παραμέτρων μέσα στο `SpatialReferenceSystem`. |

### Δείτε επίσης

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


