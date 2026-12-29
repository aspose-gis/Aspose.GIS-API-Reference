---
title: "Κλάση AbstractPath"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.AbstractPath. Ένα AbstractPath είναι μια βασική κλάση για κλάσεις που καθορίζουν μια μοναδική θέση σε ένα περιβάλλον παρόμοιο με σύστημα αρχείων, όπως το τοπικό σύστημα αρχείων, απομακρυσμένη αποθήκευση αρχείων ή ένα αρχείο ZIP, μεταξύ άλλων."
type: docs
weight: 10
url: /el/net/aspose.gis/abstractpath/
---
## AbstractPath class

Ένα `AbstractPath` είναι μια βασική κλάση για κλάσεις που καθορίζουν μια μοναδική θέση σε ένα περιβάλλον παρόμοιο με σύστημα αρχείων, όπως το τοπικό σύστημα αρχείων, απομακρυσμένη αποθήκευση αρχείων ή ένα αρχείο ZIP, μεταξύ άλλων.

```csharp
public abstract class AbstractPath
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Λαμβάνει μια αναπαράσταση συμβολοσειράς της τοποθεσίας αυτού του `AbstractPath`. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Λαμβάνει έναν χαρακτήρα διαχωριστή που χρησιμοποιείται για το διαχωρισμό επιπέδων καταλόγου της συμβολοσειράς [`Location`](./location/). |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Δημιουργεί ένα `AbstractPath` που αντιπροσωπεύει μια θέση στο τοπικό σύστημα αρχείων. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Δημιουργεί ένα `AbstractPath` από ένα Stream. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Συνδυάζει αυτό το `AbstractPath` με τα καθορισμένα στοιχεία διαδρομής. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Διαγράφει ένα αρχείο που δείχνει αυτή η διαδρομή. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Επιστρέφει την επέκταση αυτού του `AbstractPath`. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Επιστρέφει το όνομα αρχείου και την επέκταση αυτού του `AbstractPath`. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Επιστρέφει το όνομα αρχείου αυτού του `AbstractPath` χωρίς την επέκταση. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η διαδρομή δείχνει σε ένα υπάρχον αρχείο που μπορεί να ανοιχθεί για ανάγνωση. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Επιστρέφει διαδρομές που βρίσκονται μέσα σε αυτό το `AbstractPath`, εάν είναι κατάλογος. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Ανοίγει αυτό το `AbstractPath` ως αρχείο. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Επιστρέφει ένα νέο `AbstractPath` με την επέκταση αρχείου να έχει αλλάξει στην καθορισμένη τιμή. |

## Σχόλια

Ένα `AbstractPath` μπορεί να καθορίζει μια θέση σε τοπικό σύστημα αρχείων, σε απομακρυσμένο σύστημα αρχείων ή σε εξωτερική αποθήκευση όπως το Azure Blob storage, κ.λπ. Η θέση μπορεί να δείχνει σε υπάρχοντα ή μη υπάρχοντα αντικείμενα τύπου αρχείου, αντικείμενα τύπου καταλόγου, ή να έχει οποιαδήποτε άλλη σημασία που είναι λογική για το περιβάλλον στο οποίο ανήκει. Για παράδειγμα, ένας κληρονόμος του `AbstractPath` που αντιπροσωπεύει μια θέση στο τοπικό σύστημα αρχείων μπορεί να δείχνει σε ένα υπάρχον αρχείο, κατάλογο ή σε μια θέση στο σύστημα αρχείων που δεν έχει δημιουργηθεί ακόμη. Για να γίνει διαθέσιμη μια νέα αποθήκευση τύπου σύστημα αρχείων στο `Aspose.GIS`, πρέπει να κληρονομήσετε αυτήν την κλάση και να υλοποιήσετε τις αφηρημένες μεθόδους της.

### Δείτε επίσης

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


