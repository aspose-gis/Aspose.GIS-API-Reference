---
title: "GpxOptions Κλάση"
type: docs
weight: 20
url: /el/python-net/aspose.gis.formats.gpx/gpxoptions/
---

**Summary:** Driver-specific options for GPX format.

**Module:** [aspose.gis.formats.gpx](/psd/python-net/aspose.gis.formats.gpx/)

**Full Name:** aspose.gis.formats.gpx.GpxOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [GpxOptions()](#GpxOptions__1) | Δημιουργήστε νέα παρουσία. |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| close_linear_ring | bool | r/w | Καθορίζει εάν κλείσει ένα ανοιχτό [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) σε κάθε γεωμετρία. Η προεπιλογή είναι <see langword=\"false\" />. |
| create_midpoints | bool | r/w | Καθορίζει εάν προσθέσει ένα νέο σημείο στη μέση σε κάθε τμήμα της γεωμετρίας. Η προεπιλογή είναι <see langword=\"false\" />. |
| delete_near_points | bool | r/w | Καθορίζει εάν διαγράψει κοντινά σημεία σε κάθε γεωμετρία. Η προεπιλογή είναι <see langword=\"false\" />. |
| delete_near_points_distance | double | r/w | Καθορίζει την απόσταση για [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). Η προεπιλογή είναι <see langword="0" />. |
| linearization_tolerance | double | r/w | Μια ανοχή που χρησιμοποιείται για την εξομάλυνση των γεωμετριών καμπύλης. |
| m_attribute | string | r/w | Καθορίζει ποια ιδιότητα GPX θα εξαχθεί ως συντεταγμένη 'M' των σημείων ενδιαφέροντος, σημείων διαδρομής και σημείων ίχνους.<br/>            Η συμπεριφορά είναι η ίδια με [GpxOptions.z_attribute](/psd/python-net/aspose.gis.formats.gpx/gpxoptions/), προεπιλογή είναι <see langword="null" />. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Ένα [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη M<br/>            όταν οι γεωμετρίες προστίθενται στο [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Η προεπιλεγμένη τιμή είναι [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| nested_attribute_separator | string | r | Συμβολοσειρά για το διαχωρισμό του ονόματος της ένθετης ιδιότητας και των δεικτών της. Προεπιλογή είναι το διπλό κάτω παύλο "__". |
| read_nested_attributes | bool | r/w | Καθορίζει εάν τα σημεία GPX, όπως 'trkpt' και 'rtept', περιέχουν εσωτερικές ιδιότητες και αν πρέπει να διαβαστούν. Προεπιλογή είναι <see langword="false" />. |
| simplify_segments | bool | r/w | Καθορίζει αν θα διαγραφούν σημεία που βρίσκονται στο ίδιο τμήμα σε κάθε γεωμετρία. Η προεπιλογή είναι <see langword="false" />. |
| simplify_segments_distance | double | r/w | Καθορίζει την απόσταση για [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). Η προεπιλογή είναι <see langword="0" />. |
| validate_geometries_on_write | bool | r/w | Καθορίζει αν οι γεωμετρίες πρέπει να επικυρωθούν όταν προστίθενται στο επίπεδο.<br/>            Εάν οριστεί σε <see langword="true" />, καλείται το [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) για κάθε<br/>            γεωμετρία όταν προστίθεται στο επίπεδο, και εάν η επικύρωση αποτύχει ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) είναι <see langword="false" />), ρίχνεται [GisException](/psd/python-net/aspose.gis/gisexception/). |
| write_polygons_as_lines | bool | r/w | Καθορίζει αν επιτρέπεται η μετατροπή πολυγώνου ή πολλαπλού πολυγώνου σε γραμμή. Η προεπιλογή είναι <see langword="false" />. |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Ένα [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) που θα εφαρμοστεί στις συντεταγμένες X και Y<br/>            όταν οι γεωμετρίες προστίθενται στο [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Η προεπιλεγμένη τιμή είναι [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_attribute | string | r/w | Καθορίζει ποια ιδιότητα GPX θα εξαχθεί ως συντεταγμένη 'Z' των σημείων ενδιαφέροντος, σημείων διαδρομής και σημείων ίχνους.<br/>            Εάν <see langword="null" /> - καμία ιδιότητα δεν θα εξαχθεί ως συντεταγμένη 'Z'.<br/>            Προεπιλογή είναι "ele".<br/>            Πιθανές τιμές είναι τα ονόματα όλων των ιδιοτήτων GPX XML που μπορούν να αναπαρασταθούν ως double (π.χ. "speed", "magvar", "geoidheight" κλπ). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Ένα [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) που θα εφαρμοστεί στη συντεταγμένη Z<br/>            όταν οι γεωμετρίες προστίθενται στο [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) ή όταν διαβάζονται από το [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            Η προεπιλεγμένη τιμή είναι [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GpxOptions() {#GpxOptions__1}


```
 GpxOptions() 
```

Δημιουργήστε νέα παρουσία.

