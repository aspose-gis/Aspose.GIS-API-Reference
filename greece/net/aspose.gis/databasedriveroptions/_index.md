---
title: "Κλάση DatabaseDriverOptions"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.DatabaseDriverOptions κλάση. Επιλογές για έναν DatabaseDriver"
type: docs
weight: 1420
url: /el/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

Επιλογές για έναν [`DatabaseDriver`](../databasedriver/).

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Καθορίζει αν κλείσει ένα ανοιχτό LinearRing σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Καθορίζει αν προσθέσει ένα νέο σημείο στη μέση κάθε τμήματος της γεωμετρίας. Η προεπιλογή είναι `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Καθορίζει αν διαγραφούν τα κοντινά σημεία σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Καθορίζει την απόσταση για το [`DeleteNearPoints`](../driveroptions/deletenearpoints/). Η προεπιλογή είναι `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Μια ανοχή για την εξομάλυνση των καμπυλωτών γεωμετριών. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη M όταν τα γεωμετρία προστίθενται στο [`VectorLayer`](../vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Καθορίζει αν διαγραφούν τα σημεία που βρίσκονται στο ίδιο τμήμα σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Καθορίζει την απόσταση για το [`SimplifySegments`](../driveroptions/simplifysegments/). Η προεπιλογή είναι `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Καθορίζει πώς πρέπει να αντιμετωπίζεται το SRS των άγνωστων γεωμετριών για τη βάση δεδομένων όταν προστίθενται στο επίπεδο. Η προεπιλεγμένη τιμή είναι ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Καθορίζει αν τα γεωμετρία πρέπει να επικυρώνονται όταν προστίθενται στο επίπεδο. Εάν οριστεί σε `true`, καλείται το [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) για κάθε γεωμετρία όταν προστίθεται στο επίπεδο, και εάν η επικύρωση αποτύχει ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) είναι `false`), ρίχνεται το [`GisException`](../gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Καθορίζει αν επιτρέπεται η μετατροπή πολυγώνου ή πολλαπλού πολυγώνου σε γραμμή (linestring). Η προεπιλογή είναι `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../precisionmodel/) που θα εφαρμοστεί στις συντεταγμένες X και Y όταν τα γεωμετρία προστίθενται στο [`VectorLayer`](../vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη Z όταν τα γεωμετρία προστίθενται στο [`VectorLayer`](../vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../precisionmodel/exact/). |

### Δείτε επίσης

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


