---
title: "Κλάση GeoTiffOptions"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Formats.GeoTiff.GeoTiffOptions κλάση. Ειδικές επιλογές οδηγού για τη μορφή GeoTiff"
type: docs
weight: 1940
url: /el/net/aspose.gis.formats.geotiff/geotiffoptions/
---
## GeoTiffOptions class

Επιλογές οδηγού για τη μορφή GeoTiff.

```csharp
public class GeoTiffOptions : RasterDriverOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [GeoTiffOptions](geotiffoptions/)() | Δημιουργήστε νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Καθορίζει αν κλείσει ένα ανοιχτό LinearRing σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Καθορίζει αν προσθέσει ένα νέο σημείο στη μέση κάθε τμήματος της γεωμετρίας. Η προεπιλογή είναι `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Καθορίζει αν διαγραφούν τα κοντινά σημεία σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Καθορίζει την απόσταση για [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Η προεπιλογή είναι `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Μια ανοχή για την εξομάλυνση των καμπυλωτών γεωμετριών. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη M όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Καθορίζει αν διαγραφούν τα σημεία που βρίσκονται στο ίδιο τμήμα σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Καθορίζει την απόσταση για [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Η προεπιλογή είναι `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Καθορίζει αν οι γεωμετρίες πρέπει να επικυρωθούν όταν προστίθενται στο στρώμα. Εάν οριστεί σε `true`, καλείται το [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) για κάθε γεωμετρία όταν προστίθεται στο στρώμα, και εάν η επικύρωση αποτύχει ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) είναι `false`), ρίχνεται το [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Καθορίζει αν επιτρέπεται η μετατροπή πολυγώνου ή πολλαπλού πολυγώνου σε γραμμή (linestring). Η προεπιλογή είναι `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στις συντεταγμένες X και Y όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη Z όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Δείτε επίσης

* class [RasterDriverOptions](../../aspose.gis/rasterdriveroptions/)
* namespace [Aspose.Gis.Formats.GeoTiff](../../aspose.gis.formats.geotiff/)
* assembly [Aspose.GIS](../../)


