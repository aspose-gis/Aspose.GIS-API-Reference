---
title: "Κλάση Unit"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.SpatialReferencing.Unit κλάση. Αντιπροσωπεύει μονάδα μέτρησης"
type: docs
weight: 4740
url: /el/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Αναπαριστά μονάδα μέτρησης.

```csharp
public class Unit : IdentifiableObject
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Δημιουργήστε νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Λάβετε Unit που αντιπροσωπεύει μοίρες. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Λάβετε Unit που αντιπροσωπεύει μέτρα. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Λάβετε Unit που αντιπροσωπεύει ακτίνια. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέψτε τον κωδικό του. Διαφορετικά - επιστρέψτε -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Συντελεστής προς μέτρο, εάν αυτή είναι μονάδα μήκους, συντελεστής προς ακτίνιο, εάν αυτή είναι μονάδα γωνίας. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Όνομα αυτού του αντικειμένου. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Μετατρέπει το όρισμα σε μονάδα, όπως περιγράφεται από αυτήν την παρουσία. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Μετατρέπει το όρισμα από μονάδα, όπως περιγράφεται από αυτήν την παρουσία, σε ακτίνια ή μέτρα. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |

### Δείτε επίσης

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


