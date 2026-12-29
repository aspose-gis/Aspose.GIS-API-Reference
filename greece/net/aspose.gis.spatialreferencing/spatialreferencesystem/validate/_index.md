---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος SpatialReferenceSystem. Προσδιορίστε αν αυτό το SRS είναι έγκυρο"
type: docs
weight: 240
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Καθορίστε εάν αυτό το SRS είναι έγκυρο.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| errorMessage | String& | Εάν η μέθοδος επιστρέψει `false`, τότε αυτή είναι η περιγραφή της μη εγκυρότητας. |

### Τιμή επιστροφής

`true` εάν το SRS είναι έγκυρο, `false` διαφορετικά

## Σχόλια

Ένα έγκυρο SRS πρέπει να έχει έγκυρο έλλειψο. - Το Geographic SRS πρέπει να έχει ακριβώς έναν άξονα Ανατολή/Δύση, ακριβώς έναν άξονα Βόρεια/Νότο, και προαιρετικό άξονα Πάνω/Κάτω (ο προαιρετικός άξονας υπάρχει όταν το Geographic SRS είναι σύνθετο από 2D Geographic SRS και κατακόρυφο SRS). - Το Projected SRS πρέπει να έχει ακριβώς έναν άξονα Ανατολή/Δύση, ακριβώς έναν άξονα Βόρεια/Νότο, και προαιρετικό άξονα Πάνω/Κάτω (ο προαιρετικός άξονας υπάρχει όταν το Projected SRS είναι σύνθετο από 2D Geographic SRS και κατακόρυφο SRS). - Το Geocentric SRS πρέπει να έχει ακριβώς έναν άξονα Ανατολή/Δύση, ακριβώς έναν άξονα Βόρεια/Νότο και ακριβώς έναν Άλλο άξονα. - Το Vertical SRS πρέπει να έχει ακριβώς έναν άξονα Πάνω/Κάτω. - Το Local SRS πρέπει να έχει τουλάχιστον έναν άξονα. Οι κατευθύνσεις των αξόνων δεν μετρούνται. - Το Compound SRS πρέπει να είναι συνδυασμός ενός έγκυρου Geographic/Projected και ενός έγκυρου Vertical SRS.

### Δείτε επίσης

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


