---
title: "Κλάση Identifier"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.SpatialReferencing.Identifier. Αντιπροσωπεύει ένα αναγνωριστικό, μια αναφορά σε εξωτερική περιγραφή ενός αντικειμένου. Εάν δημιουργήσετε ένα SRS από WKT, το Identifier αντιστοιχεί στη λέξη-κλειδί AUTHORITY."
type: docs
weight: 4610
url: /el/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Αντιπροσωπεύει ένα αναγνωριστικό - μια αναφορά σε εξωτερική περιγραφή ενός αντικειμένου. Εάν δημιουργήσετε ένα SRS από WKT, το `Identifier` αντιστοιχεί στη λέξη-κλειδί "AUTHORITY".

```csharp
public class Identifier : IEquatable<Identifier>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Identifier](identifier/)(string, string) | Δημιουργήστε νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Ένα όνομα αρχής, που παρείχε ένα [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/). |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Ένας μοναδικός τρόπος για να αντιπροσωπεύσετε ένα αντικείμενο μέσα σε ένα [`AuthorityName`](./authorityname/). |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Δημιουργεί νέο Identifier που αντιπροσωπεύει αναγνωριστικό EPSG με κωδικό *epsgCode*. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Δείχνει εάν το τρέχον αντικείμενο είναι ίσο με άλλο αντικείμενο του ίδιου τύπου. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Καθορίζει εάν το συγκεκριμένο αντικείμενο είναι ίσο με το τρέχον αντικείμενο. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Εάν αυτό το αντικείμενο αντιπροσωπεύει ένα έγκυρο αναγνωριστικό EPSG (π.χ. - το όνομα αρχής είναι "EPSG" και το μοναδικό αναγνωριστικό αρχής είναι ακέραιος) - επιστρέψτε το. Διαφορετικά - επιστρέψτε -1. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Λειτουργεί ως η προεπιλεγμένη συνάρτηση κατακερματισμού. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Υλοποιεί τον τελεστή ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Υλοποιεί τον τελεστή !=. |

## Παραδείγματα

Το σύστημα αναφοράς χώρου WGS 84 έχει κωδικό EPSG 4326, οπότε μπορεί να περιέχει αναγνωριστικό:

```csharp
new  {  = "EPSG",  = 4326 };
```

Το έλλειψο WGS 84 έχει κωδικό EPSG 7030, και μπορεί να περιέχει αναγνωριστικό:

```csharp
new  {  = "EPSG",  = 7030 };
```

### Δείτε επίσης

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


