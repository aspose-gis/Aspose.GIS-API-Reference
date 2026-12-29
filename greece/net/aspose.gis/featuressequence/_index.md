---
title: "Κλάση FeaturesSequence"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.FeaturesSequence. FeaturesSequence αντιπροσωπεύει ένα σύνολο διανυσματικών χαρακτηριστικών."
type: docs
weight: 1660
url: /el/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` αντιπροσωπεύει ένα σύνολο διανυσματικών χαρακτηριστικών.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Λαμβάνει τη συλλογή των προσαρμοσμένων ιδιοτήτων για τα χαρακτηριστικά σε αυτό το [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Αποκτά το σύστημα αναφοράς χώρου αυτής της ακολουθίας χαρακτηριστικών. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Επιστρέφει έναν επαναλήπτη που διασχίζει τη συλλογή. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Αποκτά την χωρική έκταση αυτού του στρώματος. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Διαχωρίζει τα χαρακτηριστικά ανά τύπο γεωμετρίας. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού ίση με τη δοσμένη τιμή. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μεγαλύτερη από τη δοσμένη τιμή. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μεγαλύτερη ή ίση με τη δοσμένη τιμή. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Φιλτράρει χαρακτηριστικά βάσει του εύρους. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Φιλτράρει χαρακτηριστικά βάσει της ένωσης όλων των γεωμετριών σε άλλη σειρά χαρακτηριστικών. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Φιλτράρει χαρακτηριστικά βάσει της δοσμένης γεωμετρίας. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Συνδυάζοντας κριτήρια επιλογής σε ένα ενιαίο ερώτημα χρησιμοποιώντας linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού διαφορετική από τη δοσμένη τιμή. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Επιλέγει χαρακτηριστικά με χαρακτηριστικό διαφορετικό από το null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Επιλέγει χαρακτηριστικά με χαρακτηριστικό ίσο με το null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Επιλέγει χαρακτηριστικά με ορισμένο χαρακτηριστικό. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μικρότερη από τη δοσμένη τιμή. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μικρότερη ή ίση με τη δοσμένη τιμή. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Επιλέγει χαρακτηριστικά όπου το καθορισμένο χαρακτηριστικό δεν είναι ορισμένο. |

### Δείτε επίσης

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


