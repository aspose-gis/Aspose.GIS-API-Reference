---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Ιδιότητα SpatialReferenceSystem. Επιστρέφει εάν αυτό το SRS είναι σύνθετο, ένωση δύο SRS. Οι παρακάτω συνδυασμοί SRS σε σύνθετο SRS θεωρούνται έγκυροι: Geographic SRS  Vertical SRS – σε αυτή την περίπτωση ο τύπος του σύνθετου SRS θα είναι Geographic. Projected SRS  Vertical SRS – σε αυτή την περίπτωση ο τύπος του σύνθετου SRS θα είναι Projected. Εάν ο συνδυασμός των SRS διαφέρει, ο τύπος του σύνθετου SRS θα είναι Unknown."
type: docs
weight: 130
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

Επιστρέφει αν αυτό το SRS είναι σύνθετο (ένωση δύο SRS). Οι ακόλουθοι συνδυασμοί SRS σε σύνθετο SRS θεωρούνται έγκυροι: Geographic SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Geographic. Projected SRS + Vertical SRS, σε αυτήν την περίπτωση ο τύπος του σύνθετου SRS θα είναι Projected. Εάν ο συνδυασμός των SRS διαφέρει, ο τύπος του σύνθετου SRS θα είναι Unknown.

```csharp
public virtual bool IsCompound { get; }
```

## Σχόλια

Στο WKT αυτό είναι COMPD_CS.

### Δείτε επίσης

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


