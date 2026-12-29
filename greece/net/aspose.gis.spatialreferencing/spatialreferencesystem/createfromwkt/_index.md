---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος SpatialReferenceSystem. Δημιουργεί ένα νέο SpatialReferenceSystem βάσει της συμβολοσειράς κειμένου WKT WellKnown Text."
type: docs
weight: 20
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Δημιουργεί ένα νέο `SpatialReferenceSystem` βασισμένο σε συμβολοσειρά WKT (Well-Known Text).

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| wkt | String | Συμβολοσειρά WKT. |

### Τιμή επιστροφής

Νέο `SpatialReferenceSystem`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| FormatException | Η ιεραρχία των τιμών wkt, η σειρά ή οι τύποι τους, είναι λανθασμένα. |
| NotSupportedException | Το ριζικό στοιχείο WKT δεν υποστηρίζεται (για παράδειγμα είναι FITTED_CS). |

### Δείτε επίσης

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


