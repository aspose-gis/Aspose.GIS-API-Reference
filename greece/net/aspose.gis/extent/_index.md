---
title: "Κλάση Extent"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.Extent. Ένα δισδιάστατο χωρικό πλαίσιο ορίων"
type: docs
weight: 1610
url: /el/net/aspose.gis/extent/
---
## Extent class

Ένα δισδιάστατο χωρικό πλαίσιο περιορισμού.

```csharp
public class Extent : IEquatable<Extent>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Extent](extent/#constructor)() | Δημιουργεί νέα παρουσία. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Δημιουργεί νέα παρουσία. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Δημιουργεί νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Κέντρο του ορίου. |
| [Height](../../aspose.gis/extent/height/) { get; } | Ύψος του ορίου. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Καθορίζει αν αυτό το `Extent` είναι έγκυρο. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) συσχετισμένο με αυτό το όριο. Μπορεί να είναι `null` εάν το [`SpatialReferenceSystem`](./spatialreferencesystem/) είναι άγνωστο. Χρησιμοποιήστε το [`GetTransformed`](./gettransformed/) για να μετασχηματίσετε το όριο μεταξύ διαφορετικών συστημάτων αναφοράς χώρου. |
| [Width](../../aspose.gis/extent/width/) { get; } | Πλάτος του εύρους. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | Μέγιστη τιμή της συντεταγμένης X. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | Ελάχιστη τιμή της συντεταγμένης X. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Μέγιστη τιμή της συντεταγμένης Y. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Ελάχιστη τιμή της συντεταγμένης Y. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Κλωνοποιεί αυτό το αντικείμενο. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Καθορίζει εάν αυτό το εύρος περιέχει το όρισμα. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Καθορίζει εάν αυτό το εύρος περιέχει το όρισμα. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Καθορίζει εάν αυτό το εύρος περιέχει μια συντεταγμένη που ορίζεται από τα ορίσματα. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Δείχνει εάν το τρέχον αντικείμενο είναι ίσο με άλλο αντικείμενο του ίδιου τύπου. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Καθορίζει εάν το συγκεκριμένο αντικείμενο είναι ίσο με το τρέχον αντικείμενο. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Λειτουργεί ως η προεπιλεγμένη συνάρτηση κατακερματισμού. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Επιστρέφει νέο εύρος στο καθορισμένο [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) που περιέχει αυτό το εύρος. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Μεγαλώνει αυτό το εύρος ώστε να περιλαμβάνει το όρισμα. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Μεγαλώνει αυτό το εύρος ώστε να περιλαμβάνει το καθορισμένο σημείο. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Μεγαλώνει αυτό το εύρος κατά τον άξονα X ώστε να περιλαμβάνει την καθορισμένη τιμή. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Μεγαλώνει αυτό το εύρος κατά τον άξονα Y ώστε να περιλαμβάνει την καθορισμένη τιμή. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Καθορίζει εάν αυτό το εύρος τέμνει το όρισμα. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Καθορίζει εάν αυτό το εύρος τέμνει το όρισμα. |
| [Normalize](../../aspose.gis/extent/normalize/)() | Ανταλλάσσει [`XMin`](./xmin/) με [`XMax`](./xmax/) εάν το [`Width`](./width/) είναι αρνητικό και το [`YMin`](./ymin/) με το [`YMax`](./ymax/) εάν το [`Height`](./height/) είναι αρνητικό. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Μετατρέπει αυτό το εύρος σε ένα ορθογώνιο πολύγωνο που το αντιπροσωπεύει. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [operator ==](../../aspose.gis/extent/op_equality/) | Υλοποιεί τον τελεστή '=='. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | Υλοποιεί τον τελεστή '!='. |

### Δείτε επίσης

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


