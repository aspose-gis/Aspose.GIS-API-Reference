---
title: "Διεπαφή IFromDefinitionDataSource"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource διεπαφή. Παρέχει τη δυνατότητα ανάγνωσης γεωχωρικών δεδομένων από τη βάση δεδομένων μέσω LINQ και την ενημέρωσή τους."
type: docs
weight: 1770
url: /el/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Παρέχει τη δυνατότητα ανάγνωσης γεωχωρικών δεδομένων από τη βάση δεδομένων μέσω LINQ και ενημέρωσής τους.

```csharp
public interface IFromDefinitionDataSource
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Ιδιότητα που επιστρέφει ένα αντικείμενο που υλοποιεί IQueryable, το οποίο επιτρέπει την εκτέλεση ερωτημάτων LINQ εναντίον μιας βάσης δεδομένων. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Επιτρέπει τη δημιουργία ενός κενoύ στρώματος. Αυτό μπορεί να είναι χρήσιμο όταν προστίθεται μόνο μια νέα εγγραφή στη βάση δεδομένων. Αλλά αργότερα το στρώμα μπορεί να χρησιμοποιηθεί για την επεξεργασία των νεοπροστέθειων εγγραφών. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Επιτρέπει την αποθήκευση της αλλαγής που συσσωρεύτηκε στην τελευταία εξαγόμενη στρώση. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Υποχρεωτική διαμόρφωση, τρέχουσα σύνδεση. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Δεν είναι υποχρεωτική ρύθμιση, σε περίπτωση που είναι απαραίτητο να εκτελεστεί ένα σύνολο λειτουργιών εντός μιας συναλλαγής. |

### Δείτε επίσης

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


