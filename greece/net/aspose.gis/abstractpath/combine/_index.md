---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος AbstractPath. Συνδυάζει αυτό το AbstractPath με καθορισμένα στοιχεία διαδρομής."
type: docs
weight: 50
url: /el/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Συνδυάζει αυτό το [`AbstractPath`](../) με καθορισμένα στοιχεία διαδρομής.

```csharp
public virtual AbstractPath Combine(string location)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| location | String | Ένα στοιχείο διαδρομής για προσθήκη σε αυτό το [`AbstractPath`](../). |

### Τιμή επιστροφής

Ένα νέο [`AbstractPath`](../) που δείχνει σε μια [`Location`](../location/) η οποία είναι συνδυασμός των τοποθεσιών αυτού του [`AbstractPath`](../) και του ορίσματος.

## Σχόλια

Συνήθως αυτή η μέθοδος δεν πρέπει να παρακαμφθεί από έναν κληρονόμο. Η προεπιλεγμένη υλοποίηση συνενώνει αυτό το [`Location`](../location/) με το όρισμα και καλεί τη μέθοδο [`WithLocation`](../withlocation/) με τη συνενωμένη συμβολοσειρά ως όρισμα. Το αποτέλεσμα του συνδυασμού ορίζεται ως εξής: Εάν το όρισμα αρχίζει με το [`Separator`](../separator/), το αποτέλεσμα του συνδυασμού ισούται με το όρισμα· Διαφορετικά, εάν το [`Location`](../location/) τελειώνει με το [`Separator`](../separator/), το αποτέλεσμα του συνδυασμού ισούται με ` + `· Διαφορετικά, το αποτέλεσμα ισούται με ` + + `

### Δείτε επίσης

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


