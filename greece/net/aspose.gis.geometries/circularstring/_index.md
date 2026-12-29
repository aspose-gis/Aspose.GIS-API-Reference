---
title: "Κλάση CircularString"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Geometries.CircularString κλάση. Μία καμπύλη πολλαπλών κορυφών με κυκλική παρεμβολή μεταξύ των σημείων"
type: docs
weight: 2660
url: /el/net/aspose.gis.geometries/circularstring/
---
## CircularString class

Μία καμπύλη πολλαπλών κορυφών με κυκλική παρεμβολή μεταξύ των σημείων.

```csharp
public class CircularString : Curve, ICircularString
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [CircularString](circularstring/#constructor)() | Αρχικοποιεί μια νέα παρουσία της κλάσης `CircularString`. |
| [CircularString](circularstring/#constructor_1)(ICircularString) | Αρχικοποιεί μια νέα παρουσία της κλάσης `CircularString`. |
| [CircularString](circularstring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | Αρχικοποιεί μια νέα παρουσία της κλάσης `CircularString`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Λαμβάνει τον αριθμό των διαστάσεων συντεταγμένων για αυτό το [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/circularstring/count/) { get; } | Λαμβάνει τον αριθμό των σημείων στο `CircularString`. |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Λαμβάνει τη τοπολογική διάσταση αυτού του [`Geometry`](../geometry/). |
| override [EndPoint](../../aspose.gis.geometries/circularstring/endpoint/) { get; } | Επιστρέφει ένα αντίγραφο του τελικού σημείου της καμπύλης. |
| override [GeometryType](../../aspose.gis.geometries/circularstring/geometrytype/) { get; } | Λαμβάνει τον τύπο της γεωμετρίας. |
| override [HasCurveGeometry](../../aspose.gis.geometries/circularstring/hascurvegeometry/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η γεωμετρία είναι ή περιέχει καμπύλη (μη γραμμική) γεωμετρία. |
| [HasM](../../aspose.gis.geometries/circularstring/hasm/) { get; set; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο έχει συντεταγμένη M. |
| [HasZ](../../aspose.gis.geometries/circularstring/hasz/) { get; set; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο έχει συντεταγμένη Z. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Επιστρέφει μια τιμή που υποδεικνύει εάν μια καμπύλη είναι κλειστή. Μια καμπύλη είναι κλειστή εάν το αρχικό της σημείο είναι ίσο με το τελικό σημείο. |
| override [IsEmpty](../../aspose.gis.geometries/circularstring/isempty/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο είναι κενό. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο είναι απλό από την άποψη του SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο είναι έγκυρο. |
| [Item](../../aspose.gis.geometries/circularstring/item/) { get; set; } | Ανακτά ή ορίζει το [`IPoint`](../ipoint/) στο καθορισμένο δείκτη. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/circularstring/spatialreferencesystem/) { get; set; } | Ανακτά το SpatialReferenceSystem αυτής της παρουσίασης. Αυτή η ιδιότητα μπορεί να είναι `null`, εάν το SpatialReferenceSystem δεν έχει οριστεί. Η ανάθεση νέου SpatialReferenceSystem δεν θα εκτελέσει καμία μετασχηματισμό συντεταγμένων, μόνο η αναφορά θα αλλάξει. |
| override [StartPoint](../../aspose.gis.geometries/circularstring/startpoint/) { get; } | Επιστρέφει ένα αντίγραφο του αρχικού σημείου της καμπύλης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint)(IPoint) | Προσθέτει ένα σημείο στο τέλος της κυκλικής συμβολοσειράς. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_1)(double, double) | Προσθέτει ένα σημείο στο τέλος της κυκλικής συμβολοσειράς. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_2)(double, double, double) | Προσθέτει ένα σημείο στο τέλος της κυκλικής συμβολοσειράς. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_3)(double, double, double, double) | Προσθέτει ένα σημείο στο τέλος της κυκλικής συμβολοσειράς. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Binary. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Binary. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text. |
| override [Clone](../../aspose.gis.geometries/circularstring/clone/)() | Κλωνοποιεί αυτό το αντικείμενο. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία καλύπτεται από μια καθορισμένη γεωμετρία. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία καλύπτει μια καθορισμένη γεωμετρία. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία διασχίζουν. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Αφαιρεί μια καθορισμένη γεωμετρία από αυτή τη γεωμετρία. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία είναι διαχωρισμένη από μια καθορισμένη γεωμετρία. |
| [Equals](../../aspose.gis.geometries/circularstring/equals/#equals)(ICircularString) | Δείχνει εάν το τρέχον αντικείμενο είναι ίσο με άλλο αντικείμενο του ίδιου τύπου. |
| override [Equals](../../aspose.gis.geometries/circularstring/equals/#equals_1)(object) | Καθορίζει εάν το συγκεκριμένο αντικείμενο είναι ίσο με το τρέχον αντικείμενο. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Υπολογίζει την περιοχή αυτής της γεωμετρίας. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Υπολογίζει μια περιοχή buffer γύρω από αυτή τη γεωμετρία. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Υπολογίζει το κέντρο μάζας αυτής της γεωμετρίας. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Υπολογίζει το κυρτό περίβλημα αυτής της γεωμετρίας. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Υπολογίζει την ελάχιστη απόσταση μεταξύ αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας. |
| [GetEnumerator](../../aspose.gis.geometries/circularstring/getenumerator/)() | Επιστρέφει έναν επαναλήπτη που διασχίζει τη συλλογή. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Υπολογίζει και επιστρέφει ένα περιβάλλον όριο αυτής της γεωμετρίας. |
| override [GetHashCode](../../aspose.gis.geometries/circularstring/gethashcode/)() | Λειτουργεί ως η προεπιλεγμένη συνάρτηση κατακερματισμού. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Υπολογίζει το μήκος αυτής της γεωμετρίας. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Δημιουργεί μια τομή μεταξύ αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Καθορίζει εάν αυτή η γεωμετρία τέμνει ένα καθορισμένο εύρος. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία τέμνονται. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία επικαλύπτεται με μια καθορισμένη γεωμετρία. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Καθορίζει εάν ο πίνακας τομής DE-9IM αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας ταιριάζει με το παρεχόμενο μοτίβο. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Λαμβάνει πολύγωνα που αναπαρίστανται ως γραμμές αυτής της γεωμετρίας. |
| override [Reverse](../../aspose.gis.geometries/circularstring/reverse/)() | Αντιστρέφει τη σειρά των σημείων σε αυτό το `CircularString`. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Στρογγυλοποιεί την συντεταγμένη M σε έναν καθορισμένο αριθμό δεκαδικών ψηφίων. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Στρογγυλοποιεί τις συντεταγμένες X και Y σε έναν καθορισμένο αριθμό δεκαδικών ψηφίων. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Στρογγυλοποιεί τη συντεταγμένη Z σε έναν καθορισμένο αριθμό δεκαδικών ψηφίων. |
| override [SetEmpty](../../aspose.gis.geometries/circularstring/setempty/)() | Κάνει αυτή τη [`Geometry`](../geometry/) κενή. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία χωρικά περιέχει μια καθορισμένη γεωμετρία. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία είναι χωρικά ίση με μια καθορισμένη γεωμετρία. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Δημιουργεί μια συμμετρική διαφορά μεταξύ αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας. |
| [ToEditable](../../aspose.gis.geometries/circularstring/toeditable/#toeditable)() | Ανακτά ένα επεξεργάσιμο αντίγραφο αυτού του γεωμετρικού αντικειμένου. (3 μέθοδοι) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Λαμβάνει ένα επεξεργάσιμο αντίγραφο αυτής της γεωμετρίας. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Λαμβάνει προσεγγιστική ή ισοδύναμη μη-καμπυλική έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`. (2 μέθοδοι) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Λαμβάνει προσεγγιστική ή ισοδύναμη μη-καμπυλική έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την καθορισμένη `tolerance`. (2 μέθοδοι) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Μετατρέπει αυτή τη γεωμετρία σε αναπαράσταση Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία αγγίζουν. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Ενώνει αυτή τη γεωμετρία και μια καθορισμένη γεωμετρία. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Καθορίζει εάν αυτή η γεωμετρία βρίσκεται εντός ενός καθορισμένου εύρους. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία βρίσκεται εντός μιας καθορισμένης γεωμετρίας. |
| [operator ==](../../aspose.gis.geometries/circularstring/op_equality/) | Υλοποιεί τον τελεστή ==. |
| [operator !=](../../aspose.gis.geometries/circularstring/op_inequality/) | Υλοποιεί τον τελεστή !=. |

## Σχόλια

Το `CircularString` αποτελείται από ένα ή περισσότερα τμήματα κυκλικών τόξων συνδεδεμένα άκρη με άκρη. Τα πρώτα τρία σημεία ορίζουν το πρώτο τμήμα. Το πρώτο σημείο είναι το σημείο εκκίνησης του τόξου. Το δεύτερο σημείο είναι οποιοδήποτε ενδιάμεσο σημείο στο τόξο εκτός από το σημείο εκκίνησης ή λήξης. Το τρίτο σημείο είναι το σημείο λήξης του τόξου. Τα επόμενα τόξα ορίζονται μόνο από τα ενδιάμεσα και τα τελικά σημεία τους, καθώς το σημείο εκκίνησης ορίζεται έμμεσα ως το σημείο λήξης του προηγούμενου τμήματος.

### Δείτε επίσης

* class [Curve](../curve/)
* interface [ICircularString](../icircularstring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


