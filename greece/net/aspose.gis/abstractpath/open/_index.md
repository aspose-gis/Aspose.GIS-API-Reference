---
title: "AbstractPath.Open"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος AbstractPath. Ανοίγει αυτό το AbstractPath ως αρχείο"
type: docs
weight: 120
url: /el/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Ανοίγει αυτό το `AbstractPath` ως αρχείο.

```csharp
public abstract Stream Open(FileAccess access)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| πρόσβαση | FileAccess | Καθορίζει ένα υποσύνολο λειτουργιών που μπορούν να εκτελεστούν σε ένα Stream. |

### Τιμή επιστροφής

Ένα Stream ανοιγμένο με το καθορισμένο FileAccess.

## Σχόλια

Εάν το *access* έχει το σημείο Write ενεργοποιημένο και το αρχείο δεν υπάρχει, ένας κληρονόμος πρέπει να το δημιουργήσει. Ένα `AbstractPath` μπορεί να ανοιχτεί πολλές φορές από το `Aspose.GIS`. Αυτό απαιτείται για να διαβάσετε ένα αρχείο ανεξάρτητα με πολλαπλά streams. Δεν πρέπει να αποθηκεύετε στην κρυφή μνήμη το αποτέλεσμα, αλλά να επιστρέφετε νέο Stream κάθε φορά που καλείται αυτή η μέθοδος.

### Δείτε επίσης

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


