---
title: "Κλάση VectorLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.VectorLayer class. Αντιπροσωπεύει ένα διανυσματικό στρώμα. Ένα διανυσματικό στρώμα είναι μια συλλογή γεωγραφικών χαρακτηριστικών που αποθηκεύονται σε ένα αρχείο."
type: docs
weight: 5050
url: /el/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Αντιπροσωπεύει ένα διανυσματικό στρώμα. Ένα διανυσματικό στρώμα είναι μια συλλογή γεωγραφικών χαρακτηριστικών, αποθηκευμένη σε αρχείο.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Αποκτά τη συλλογή των προσαρμοσμένων ιδιοτήτων για τα χαρακτηριστικά σε αυτό το `VectorLayer`. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Αποκτά τον αριθμό των χαρακτηριστικών σε αυτό το στρώμα. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Αποκτά το [`Driver`](./driver/) που δημιούργησε αυτό το στρώμα. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Αποκτά τον τύπο της γεωμετρίας για το στρώμα. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Αποκτά το [`Feature`](../feature/) στο καθορισμένο δείκτη. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Αποκτά το σύστημα αναφοράς χώρου αυτής της ακολουθίας χαρακτηριστικών. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Ανοίξτε το στρώμα για ανάγνωση. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Ανοίξτε το στρώμα για ανάγνωση. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Ανοίξτε το στρώμα για ανάγνωση. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Ανοίξτε το στρώμα για ανάγνωση. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Προσθέτει ένα νέο χαρακτηριστικό στο στρώμα, εάν υποστηρίζεται από το `VectorLayer`'s [`Driver`](./driver/). |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Προσθέτει ένα νέο χαρακτηριστικό με το καθορισμένο στυλ στο στρώμα, εάν υποστηρίζεται από το `VectorLayer`'s [`Driver`](./driver/). |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Δημιουργήστε ένα κλώνο στρώματος ως μορφή InMemory. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Δημιουργεί (αλλά δεν προσθέτει στο στρώμα) ένα νέο χαρακτηριστικό με ιδιότητες που ταιριάζουν με τη συλλογή ιδιοτήτων αυτού του στρώματος. Όταν ολοκληρωθεί η ρύθμιση των δεδομένων για το χαρακτηριστικό, χρησιμοποιήστε το [`Add`](./add/) για να προσθέσετε το χαρακτηριστικό στο στρώμα. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Αντιγράφει τις ιδιότητες του άλλου `VectorLayer` σε αυτό. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Αντιγράφει τις ιδιότητες του άλλου `VectorLayer` σε αυτό. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Απελευθερώνει τους πόρους που χρησιμοποιεί το `VectorLayer`. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Καθορίζει εάν το συγκεκριμένο αντικείμενο είναι ίσο με το τρέχον αντικείμενο. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Αναζητά έναν δείκτη [`Feature`](../feature/) σύμφωνα με την προϋπόθεση. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Επιστρέφει έναν επαναλήπτη που διασχίζει τη συλλογή. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Αποκτά την χωρική έκταση αυτού του στρώματος. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Συνδέει ένα στρώμα με το τρέχον στρώμα. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Συνδέει ένα στρώμα με το τρέχον στρώμα με βάση τη γεωμετρία. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Λαμβάνει το πλησιέστερο χαρακτηριστικό στο δοσμένο σημείο. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Λαμβάνει το πλησιέστερο χαρακτηριστικό στη δοσμένη συντεταγμένη. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Αφαιρέστε το [`Feature`](../feature/) στον καθορισμένο δείκτη. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Αντικαταστήστε το [`Feature`](../feature/) στον καθορισμένο δείκτη. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Διαχωρίζει τα χαρακτηριστικά ανά τύπο γεωμετρίας. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Φορτώνει το ευρετήριο χαρακτηριστικών για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως το [`WhereGreater`](../featuressequence/wheregreater/). Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε *forceRebuild* για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Φορτώνει το ευρετήριο χαρακτηριστικών για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως το [`WhereGreater`](../featuressequence/wheregreater/). Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε *forceRebuild* για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως το [`WhereIntersects`](../featuressequence/whereintersects/) και το [`NearestTo`](./nearestto/). Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε *forceRebuild* για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως το [`WhereIntersects`](../featuressequence/whereintersects/) και το [`NearestTo`](./nearestto/). Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε *forceRebuild* για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού ίση με τη δοσμένη τιμή. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μεγαλύτερη από τη δοσμένη τιμή. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μεγαλύτερη ή ίση με τη δοσμένη τιμή. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Φιλτράρει χαρακτηριστικά βάσει του εύρους. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Φιλτράρει χαρακτηριστικά βάσει της ένωσης όλων των γεωμετριών σε άλλη σειρά χαρακτηριστικών. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Φιλτράρει χαρακτηριστικά βάσει της δοσμένης γεωμετρίας. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Συνδυάζοντας κριτήρια επιλογής σε ένα ενιαίο ερώτημα χρησιμοποιώντας linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού διαφορετική από τη δοσμένη τιμή. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Επιλέγει χαρακτηριστικά με χαρακτηριστικό διαφορετικό από το null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Επιλέγει χαρακτηριστικά με χαρακτηριστικό ίσο με το null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Επιλέγει χαρακτηριστικά με ορισμένο χαρακτηριστικό. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μικρότερη από τη δοσμένη τιμή. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μικρότερη ή ίση με τη δοσμένη τιμή. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Επιλέγει χαρακτηριστικά όπου το καθορισμένο χαρακτηριστικό δεν είναι ορισμένο. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Μετατρέπει ένα στρώμα σε διαφορετική μορφή. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Μετατρέπει ένα στρώμα σε διαφορετική μορφή. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Μετατρέπει ένα στρώμα σε διαφορετική μορφή. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Μετατρέπει ένα στρώμα σε διαφορετική μορφή. |

### Δείτε επίσης

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


