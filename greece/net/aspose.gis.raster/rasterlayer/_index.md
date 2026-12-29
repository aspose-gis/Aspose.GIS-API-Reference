---
title: "Κλάση RasterLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.Raster.RasterLayer. Αντιπροσωπεύει μια ζώνη raster"
type: docs
weight: 3830
url: /el/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Αντιπροσωπεύει ένα επίπεδο raster.

```csharp
public abstract class RasterLayer : IDisposable
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Λαμβάνει τον αριθμό των ζωνών στη ζώνη raster. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Λαμβάνει τα όρια του raster. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Λαμβάνει το μέγεθος του κελιού ή του pixel του raster. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Αποκτά το [`Driver`](./driver/) που δημιούργησε αυτό το στρώμα. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Λαμβάνει το ύψος του raster σε pixel. Επίσης είναι γνωστό ως αριθμός γραμμών. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Λαμβάνει τις τιμές που αντιπροσωπεύουν το φόντο ή το 'no data' του raster. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Λαμβάνει ένα σύστημα αναφοράς χώρου του raster. Μπορεί να είναι `null` αν είναι άγνωστο. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Λαμβάνει τη συντεταγμένη x της επάνω αριστερής γωνίας του raster. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Λαμβάνει τη συντεταγμένη y της επάνω αριστερής γωνίας του raster. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Λαμβάνει το πλάτος του raster σε pixel. Επίσης είναι γνωστό ως αριθμός στηλών. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Κόβει τη στρώση raster χρησιμοποιώντας μάσκα ζώνης). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Κόβει τη στρώση raster χρησιμοποιώντας μορφή σχήματος (και μάσκα ζώνης). |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | Απελευθερώνει τους πόρους που χρησιμοποιούνται από το `RasterLayer`. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Λαμβάνει μια ζώνη με το καθορισμένο δείκτη. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Υπολογίζει το χωρικό εύρος αυτής της στρώσης. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Μετατρέπει τη συγκεκριμένη στήλη και γραμμή σε χωρική συντεταγμένη. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Υπολογίζει συνοπτικά στατιστικά που περιλαμβάνουν καταμέτρηση, άθροισμα, μέσο, ελάχιστο, μέγιστο. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Διαβάζει τις τιμές στο καθορισμένο κελί. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Διαβάζει τις τιμές στο καθορισμένο μπλοκ ως μονοδιάστατο πίνακα. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Διαβάζει και επεξεργάζεται τις τιμές ζώνης σε μια έκφραση. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει το τρέχον αντικείμενο. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Μετασχηματίζει τη στρώση raster σε άλλη. |

### Δείτε επίσης

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


