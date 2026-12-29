---
title: "Κλάση GeoJsonOptions"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Formats.GeoJson.GeoJsonOptions κλάση. Ειδικές επιλογές οδηγού για τη μορφή GeoJSON"
type: docs
weight: 1900
url: /el/net/aspose.gis.formats.geojson/geojsonoptions/
---
## GeoJsonOptions class

Επιλογές ειδικές για τον οδηγό για τη μορφή GeoJSON.

```csharp
public class GeoJsonOptions : DriverOptions
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [GeoJsonOptions](geojsonoptions/)() | Δημιουργήστε νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.geojson/geojsonoptions/arrayasstring/) { get; set; } | Καθορίζει αν εκτίθενται πίνακες JSon από συμβολοσειρές, ακέραιους ή πραγματικούς ως συμβολοσειρά. |
| [AttributesSkip](../../aspose.gis.formats.geojson/geojsonoptions/attributesskip/) { get; set; } | Ελέγχει τη μετάφραση των χαρακτηριστικών: ναι - παράλειψη όλων των χαρακτηριστικών. |
| [AutoId](../../aspose.gis.formats.geojson/geojsonoptions/autoid/) { get; set; } | Αυτόματη δημιουργία ids |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Καθορίζει αν κλείσει ένα ανοιχτό LinearRing σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Καθορίζει αν προσθέσει ένα νέο σημείο στη μέση κάθε τμήματος της γεωμετρίας. Η προεπιλογή είναι `false`. |
| [DateAsString](../../aspose.gis.formats.geojson/geojsonoptions/dateasstring/) { get; set; } | Καθορίζει αν εκτίθενται ημερομηνίες/ώρες/ημερομηνία-ώρα JSon ως συμβολοσειρά. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Καθορίζει αν διαγραφούν τα κοντινά σημεία σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Καθορίζει την απόσταση για [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Η προεπιλογή είναι `0`. |
| [Description](../../aspose.gis.formats.geojson/geojsonoptions/description/) { get; set; } | Περιγραφή σε επίπεδο συλλογής χαρακτηριστικών (για δημιουργία στρώματος) |
| [GeometryAsCollection](../../aspose.gis.formats.geojson/geojsonoptions/geometryascollection/) { get; set; } | Ελέγχει τη μετάφραση των γεωμετριών: ναι - περιτύλιξη γεωμετριών με τύπο GeometryCollection |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Μια ανοχή για την εξομάλυνση των καμπυλωτών γεωμετριών. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη M όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [Name](../../aspose.gis.formats.geojson/geojsonoptions/name/) { get; set; } | Όνομα σε επίπεδο συλλογής χαρακτηριστικών (για δημιουργία στρώματος) |
| [NestedPropertiesSeparator](../../aspose.gis.formats.geojson/geojsonoptions/nestedpropertiesseparator/) { get; set; } | Λαμβάνει ή ορίζει μια συμβολοσειρά που χρησιμοποιείται για το διαχωρισμό των στοιχείων των ένθετων χαρακτηριστικών. Η προεπιλογή είναι "_". |
| [ReadBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/readboundingboxes/) { get; set; } | Καθορίζει εάν τα πλαίσια οριοθέτησης ('bbox') πρέπει να διαβαστούν ως ιδιότητες με όνομα 'bbox_0', 'bbox_1', κ.λπ. Η προεπιλεγμένη τιμή είναι `false`. Η συμβολοσειρά [`NestedPropertiesSeparator`](./nestedpropertiesseparator/) χρησιμοποιείται στα ονόματα bbox_0, bbox_1, .. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Καθορίζει αν διαγραφούν τα σημεία που βρίσκονται στο ίδιο τμήμα σε κάθε γεωμετρία. Η προεπιλογή είναι `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Καθορίζει την απόσταση για [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Η προεπιλογή είναι `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Καθορίζει αν οι γεωμετρίες πρέπει να επικυρωθούν όταν προστίθενται στο στρώμα. Εάν οριστεί σε `true`, καλείται το [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) για κάθε γεωμετρία όταν προστίθεται στο στρώμα, και εάν η επικύρωση αποτύχει ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) είναι `false`), ρίχνεται το [`GisException`](../../aspose.gis/gisexception/). |
| [WriteBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/writeboundingboxes/) { get; set; } | Καθορίζει εάν τα αντικείμενα GeoJSON πρέπει να περιλαμβάνουν πληροφορίες για το εύρος συντεταγμένων των γεωμετριών τους. Εάν οριστεί σε `true`, ένα μέλος \"bbox\" δημιουργείται για κάθε γεωμετρία (μη μηδενική) όταν προστίθεται στο στρώμα. Η προεπιλεγμένη τιμή είναι `false`. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Καθορίζει αν επιτρέπεται η μετατροπή πολυγώνου ή πολλαπλού πολυγώνου σε γραμμή (linestring). Η προεπιλογή είναι `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.geojson/geojsonoptions/writeunsetattribute/) { get; set; } | Καθορίζει αν γράφονται μη ορισμένα χαρακτηριστικά προσθέτοντας την τιμή 'null' |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στις συντεταγμένες X και Y όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Ένα [`PrecisionModel`](../../aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη Z όταν οι γεωμετρίες προστίθενται στο [`VectorLayer`](../../aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [`VectorLayer`](../../aspose.gis/vectorlayer/). Η προεπιλεγμένη τιμή είναι [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Δείτε επίσης

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GeoJson](../../aspose.gis.formats.geojson/)
* assembly [Aspose.GIS](../../)


