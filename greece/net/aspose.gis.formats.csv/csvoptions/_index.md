---
title: "Κλάση CsvOptions"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Formats.Csv.CsvOptions κλάση. Επιλογές ειδικές για τον οδηγό του μορφότυπου CSV"
type: docs
weight: 1700
url: /el/net/aspose.gis.formats.csv/csvoptions/
---
## CsvOptions class

Επιλογές του οδηγού για τη μορφή CSV.

```csharp
public class CsvOptions : DriverOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [CsvOptions](csvoptions/)() | Δημιουργήστε νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Καθορίζει αν κλείσει ένα ανοιχτό LinearRing σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [ColumnM](../../aspose.gis.formats.csv/csvoptions/columnm/) { get; set; } | Λαμβάνει ή ορίζει ένα όνομα στήλης που περιέχει την τιμή συντεταγμένης M. Η προεπιλογή είναι `null`. |
| [ColumnWkt](../../aspose.gis.formats.csv/csvoptions/columnwkt/) { get; set; } | Λαμβάνει ή ορίζει ένα όνομα στήλης που περιέχει Well-Known Text για την αναπαράσταση γεωμετρίας. Η προεπιλογή είναι `null`. |
| [ColumnX](../../aspose.gis.formats.csv/csvoptions/columnx/) { get; set; } | Λαμβάνει ή ορίζει ένα όνομα στήλης που περιέχει την τιμή της συντεταγμένης X. Η προεπιλογή είναι `null`. |
| [ColumnY](../../aspose.gis.formats.csv/csvoptions/columny/) { get; set; } | Λαμβάνει ή ορίζει ένα όνομα στήλης που περιέχει την τιμή της συντεταγμένης Y. Η προεπιλογή είναι `null`. |
| [ColumnZ](../../aspose.gis.formats.csv/csvoptions/columnz/) { get; set; } | Λαμβάνει ή ορίζει ένα όνομα στήλης που περιέχει την τιμή της συντεταγμένης Z. Η προεπιλογή είναι `null`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Καθορίζει αν προσθέσει ένα νέο σημείο στη μέση κάθε τμήματος της γεωμετρίας. Η προεπιλογή είναι `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Καθορίζει αν διαγραφούν τα κοντινά σημεία σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Καθορίζει την απόσταση για [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Η προεπιλογή είναι `0`. |
| [Delimiter](../../aspose.gis.formats.csv/csvoptions/delimiter/) { get; set; } | Λαμβάνει ή ορίζει έναν χαρακτήρα που χρησιμοποιείται ως διαχωριστικό για τον χωρισμό τιμών. Η προεπιλογή είναι ','. |
| [DoubleQuoteEscape](../../aspose.gis.formats.csv/csvoptions/doublequoteescape/) { get; set; } | Λαμβάνει ή ορίζει έναν χαρακτήρα που χρησιμοποιείται ως χαρακτήρας διαφυγής για διπλά εισαγωγικά. Η προεπιλογή είναι '\\"'. |
| [HasAttributeNames](../../aspose.gis.formats.csv/csvoptions/hasattributenames/) { get; set; } | Καθορίζει αν υπάρχει γραμμή κεφαλίδας με ονόματα χαρακτηριστικών. Η προεπιλογή είναι `true`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Μια ανοχή για την εξομάλυνση των καμπυλωτών γεωμετριών. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη M όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Καθορίζει αν διαγραφούν τα σημεία που βρίσκονται στο ίδιο τμήμα σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Καθορίζει την απόσταση για [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Η προεπιλογή είναι `0`. |
| [StartLineNumber](../../aspose.gis.formats.csv/csvoptions/startlinenumber/) { get; set; } | Λαμβάνει ή ορίζει έναν αριθμό γραμμής μηδενικής βάσης που θα είναι η πρώτη κατά την ανάγνωση των δεδομένων. Η προεπιλογή είναι 0. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Καθορίζει αν οι γεωμετρίες πρέπει να επικυρωθούν όταν προστίθενται στο στρώμα. Εάν οριστεί σε `true`, καλείται το [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) για κάθε γεωμετρία όταν προστίθεται στο στρώμα, και εάν η επικύρωση αποτύχει ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) είναι `false`), ρίχνεται το [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Καθορίζει αν επιτρέπεται η μετατροπή πολυγώνου ή πολλαπλού πολυγώνου σε γραμμή (linestring). Η προεπιλογή είναι `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στις συντεταγμένες X και Y όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη Z όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Δείτε επίσης

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Csv](../../aspose.gis.formats.csv/)
* assembly [Aspose.GIS](../../)


