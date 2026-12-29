---
title: "Κλάση Curve"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.Geometries.Curve. Μια Curve είναι μια ακολουθία σημείων."
type: docs
weight: 2680
url: /el/net/aspose.gis.geometries/curve/
---
## Curve class

Μια `Curve` είναι μια ακολουθία σημείων.

```csharp
public abstract class Curve : Geometry, ICurve
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Λαμβάνει τον αριθμό των διαστάσεων συντεταγμένων για αυτό το [`Geometry`](../geometry/). |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Λαμβάνει τη τοπολογική διάσταση αυτού του [`Geometry`](../geometry/). |
| abstract [EndPoint](../../aspose.gis.geometries/curve/endpoint/) { get; } | Επιστρέφει ένα αντίγραφο του τελικού σημείου της καμπύλης. |
| abstract [GeometryType](../../aspose.gis.geometries/geometry/geometrytype/) { get; } | Λαμβάνει τον τύπο της γεωμετρίας. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτή η γεωμετρία είναι ή περιέχει καμπύλη (μη γραμμική) γεωμετρία. |
| virtual [HasM](../../aspose.gis.geometries/geometry/hasm/) { get; set; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο έχει συντεταγμένη M. |
| virtual [HasZ](../../aspose.gis.geometries/geometry/hasz/) { get; set; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο έχει συντεταγμένη Z. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Επιστρέφει μια τιμή που υποδεικνύει εάν μια καμπύλη είναι κλειστή. Μια καμπύλη είναι κλειστή εάν το αρχικό της σημείο είναι ίσο με το τελικό σημείο. |
| virtual [IsEmpty](../../aspose.gis.geometries/geometry/isempty/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο είναι κενό. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο είναι απλό από την άποψη του SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο είναι έγκυρο. |
| abstract [SpatialReferenceSystem](../../aspose.gis.geometries/geometry/spatialreferencesystem/) { get; set; } | Λαμβάνει το SpatialReferenceSystem αυτού του αντικειμένου. Αυτή η ιδιότητα μπορεί να είναι `null`, εάν το SpatialReferenceSystem είναι άγνωστο. Η ανάθεση νέου SpatialReferenceSystem δεν θα εκτελέσει καμία μετασχηματισμό συντεταγμένων, μόνο η αναφορά θα αλλάξει. |
| abstract [StartPoint](../../aspose.gis.geometries/curve/startpoint/) { get; } | Επιστρέφει ένα αντίγραφο του αρχικού σημείου της καμπύλης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Binary. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Binary. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text. |
| abstract [Clone](../../aspose.gis.geometries/geometry/clone/)() | Κλωνοποιεί αυτό το αντικείμενο. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία καλύπτεται από μια καθορισμένη γεωμετρία. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία καλύπτει μια καθορισμένη γεωμετρία. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία διασχίζουν. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Αφαιρεί μια καθορισμένη γεωμετρία από αυτή τη γεωμετρία. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία είναι διαχωρισμένη από μια καθορισμένη γεωμετρία. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Υπολογίζει την περιοχή αυτής της γεωμετρίας. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Υπολογίζει μια περιοχή buffer γύρω από αυτή τη γεωμετρία. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Υπολογίζει το κέντρο μάζας αυτής της γεωμετρίας. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Υπολογίζει το κυρτό περίβλημα αυτής της γεωμετρίας. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Υπολογίζει την ελάχιστη απόσταση μεταξύ αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Υπολογίζει και επιστρέφει ένα περιβάλλον όριο αυτής της γεωμετρίας. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Υπολογίζει το μήκος αυτής της γεωμετρίας. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Δημιουργεί μια τομή μεταξύ αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Καθορίζει εάν αυτή η γεωμετρία τέμνει ένα καθορισμένο εύρος. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία τέμνονται. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία επικαλύπτεται με μια καθορισμένη γεωμετρία. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Καθορίζει εάν ο πίνακας τομής DE-9IM αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας ταιριάζει με το παρεχόμενο μοτίβο. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Λαμβάνει πολύγωνα που αναπαρίστανται ως γραμμές αυτής της γεωμετρίας. |
| abstract [Reverse](../../aspose.gis.geometries/curve/reverse/)() | Αντιστρέφει αυτήν την καμπύλη. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Στρογγυλοποιεί την συντεταγμένη M σε έναν καθορισμένο αριθμό δεκαδικών ψηφίων. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Στρογγυλοποιεί τις συντεταγμένες X και Y σε έναν καθορισμένο αριθμό δεκαδικών ψηφίων. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Στρογγυλοποιεί τη συντεταγμένη Z σε έναν καθορισμένο αριθμό δεκαδικών ψηφίων. |
| virtual [SetEmpty](../../aspose.gis.geometries/geometry/setempty/)() | Κάνει αυτή τη [`Geometry`](../geometry/) κενή. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία χωρικά περιέχει μια καθορισμένη γεωμετρία. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία είναι χωρικά ίση με μια καθορισμένη γεωμετρία. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Δημιουργεί μια συμμετρική διαφορά μεταξύ αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας. |
| [ToEditable](../../aspose.gis.geometries/curve/toeditable/#toeditable)() | Λαμβάνει ένα επεξεργάσιμο αντίγραφο αυτής της γεωμετρίας. (2 μέθοδοι) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Λαμβάνει ένα επεξεργάσιμο αντίγραφο αυτής της γεωμετρίας. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/#tolineargeometry_2)() | Λαμβάνει προσεγγιστική ή ισοδύναμη μη-καμπυλική έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`. (2 μέθοδοι) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/#tolineargeometry_3)(double) | Λαμβάνει προσεγγιστική ή ισοδύναμη μη-καμπυλική έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την καθορισμένη `tolerance`. (2 μέθοδοι) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Μετατρέπει αυτή τη γεωμετρία σε αναπαράσταση Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία αγγίζουν. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Ενώνει αυτή τη γεωμετρία και μια καθορισμένη γεωμετρία. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Καθορίζει εάν αυτή η γεωμετρία βρίσκεται εντός ενός καθορισμένου εύρους. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Καθορίζει εάν αυτή η γεωμετρία βρίσκεται εντός μιας καθορισμένης γεωμετρίας. |

### Δείτε επίσης

* class [Geometry](../geometry/)
* interface [ICurve](../icurve/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


