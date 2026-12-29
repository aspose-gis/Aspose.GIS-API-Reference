---
title: "Κλάση MultiStreamPath"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.MultiStreamPath κλάση. Αυτή η κλάση λειτουργεί με μορφές που περιέχουν πολλά αρχεία."
type: docs
weight: 3430
url: /el/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Αυτή η κλάση λειτουργεί με μορφές που περιέχουν πολλά αρχεία.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Δημιουργήστε μια παρουσία του `MultiStreamPath`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Λαμβάνει μια αναπαράσταση συμβολοσειράς της τοποθεσίας αυτού του `AbstractPath`. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Λαμβάνει έναν χαρακτήρα διαχωριστή που χρησιμοποιείται για το διαχωρισμό επιπέδων καταλόγου της συμβολοσειράς [`Location`](./location/). |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Ένα σύνολο πραγματικών ροών που αντιστοιχίζονται σε ονόματα αρχείων. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Συνδυάζει αυτό το [`AbstractPath`](../abstractpath/) με τα καθορισμένα στοιχεία διαδρομής. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Διαγράφει ένα αρχείο που δείχνει αυτή η διαδρομή. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Καταστρέψτε το αντικείμενο και τα περιεχόμενά του. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Επιστρέφει την επέκταση αυτού του [`AbstractPath`](../abstractpath/). |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Επιστρέφει το όνομα αρχείου και την επέκταση αυτού του [`AbstractPath`](../abstractpath/). |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Επιστρέφει το όνομα αρχείου αυτού του [`AbstractPath`](../abstractpath/) χωρίς την επέκταση. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η διαδρομή δείχνει σε ένα υπάρχον αρχείο που μπορεί να ανοιχθεί για ανάγνωση. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Επιστρέφει διαδρομές που βρίσκονται μέσα σε αυτό το `AbstractPath`, εάν είναι κατάλογος. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Αφηρεί ένα σύνολο ανοιχτών ροών πολλαπλών μορφών αρχείων ως διαδρομή για πρόσβαση σε δεδομένα. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Επιστρέφει ένα νέο [`AbstractPath`](../abstractpath/) με την επέκταση αρχείου αλλαγμένη στην καθορισμένη τιμή. |

### Δείτε επίσης

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


