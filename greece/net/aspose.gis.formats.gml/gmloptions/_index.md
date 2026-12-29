---
title: "Κλάση GmlOptions"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Formats.Gml.GmlOptions κλάση. Ειδικές επιλογές οδηγού για τη μορφή GML"
type: docs
weight: 1960
url: /el/net/aspose.gis.formats.gml/gmloptions/
---
## GmlOptions class

Επιλογές ειδικές για τον οδηγό της μορφής GML.

```csharp
public class GmlOptions : DriverOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [GmlOptions](gmloptions/)() | Δημιουργήστε νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Καθορίζει αν κλείσει ένα ανοιχτό LinearRing σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Καθορίζει αν προσθέσει ένα νέο σημείο στη μέση κάθε τμήματος της γεωμετρίας. Η προεπιλογή είναι `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Καθορίζει αν διαγραφούν τα κοντινά σημεία σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Καθορίζει την απόσταση για [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Η προεπιλογή είναι `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Μια ανοχή για την εξομάλυνση των καμπυλωτών γεωμετριών. |
| [LoadSchemasFromInternet](../../aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/) { get; set; } | Καθορίζει αν το Aspose.GIS επιτρέπεται να φορτώνει σχήμα XML από το Διαδίκτυο. Εάν οριστεί σε `false`, σχήματα με απόλυτες URI που δεν ξεκινούν με 'file://' δεν θα φορτωθούν. Η προεπιλογή είναι `false`. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη M όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.gml/gmloptions/nestedpropertiesseparator/) { get; set; } | Λαμβάνει ή ορίζει μια συμβολοσειρά που χρησιμοποιείται για το διαχωρισμό των στοιχείων των ένθετων χαρακτηριστικών. Η προεπιλογή είναι "_". |
| [RestoreSchema](../../aspose.gis.formats.gml/gmloptions/restoreschema/) { get; set; } | Καθορίζει αν το Aspose.GIS επιτρέπεται να αναλύει ιδιότητες σε αρχείο Gml όταν λείπει ή δεν μπορεί να φορτωθεί ένα σχήμα XML. Εάν οριστεί σε `true`, ο αναγνώστης Aspose.GIS δεν απαιτεί την παρουσία σχήματος XML. Η προεπιλογή είναι `false`. |
| [SchemaLocation](../../aspose.gis.formats.gml/gmloptions/schemalocation/) { get; set; } | Λίστα ζευγών URI χωρισμένων με κενό. Το πρώτο URI σε κάθε ζεύγος είναι το URI του ονοματοχώρου, το δεύτερο URI είναι μια Διαδρομή προς το σχήμα XML του ονοματοχώρου. Εάν οριστεί σε `null`, το [`GmlDriver`](../gmldriver/) θα προσπαθήσει να διαβάσει το schemaLocation από το ριζικό στοιχείο του εγγράφου. Η προεπιλογή είναι `null`. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Καθορίζει αν διαγραφούν τα σημεία που βρίσκονται στο ίδιο τμήμα σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Καθορίζει την απόσταση για [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Η προεπιλογή είναι `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Καθορίζει αν οι γεωμετρίες πρέπει να επικυρωθούν όταν προστίθενται στο στρώμα. Εάν οριστεί σε `true`, καλείται το [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) για κάθε γεωμετρία όταν προστίθεται στο στρώμα, και εάν η επικύρωση αποτύχει ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) είναι `false`), ρίχνεται το [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Καθορίζει αν επιτρέπεται η μετατροπή πολυγώνου ή πολλαπλού πολυγώνου σε γραμμή (linestring). Η προεπιλογή είναι `false`. |
| [XmlResolver](../../aspose.gis.formats.gml/gmloptions/xmlresolver/) { get; set; } | Ένα [`XmlResolver`](./xmlresolver/) που χρησιμοποιείται για την επίλυση εξωτερικών πόρων. Η προεπιλογή είναι XmlUrlResolver. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στις συντεταγμένες X και Y όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη Z όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Δείτε επίσης

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gml](../../aspose.gis.formats.gml/)
* assembly [Aspose.GIS](../../)


