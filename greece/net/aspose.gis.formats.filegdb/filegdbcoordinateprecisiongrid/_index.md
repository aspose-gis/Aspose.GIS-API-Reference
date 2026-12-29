---
title: "Κλάση FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid κλάση. Πλέγμα ακρίβειας συντεταγμένων μέσα σε ένα επίπεδο FileGDB"
type: docs
weight: 1840
url: /el/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Πλέγμα ακρίβειας συντεταγμένων μέσα σε ένα στρώμα FileGDB.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | Ο προεπιλεγμένος κατασκευαστής. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Λαμβάνει ή ορίζει την προέλευση της συντεταγμένης M. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Λαμβάνει ή ορίζει την κλίμακα της συντεταγμένης M. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Λαμβάνει ή ορίζει την αρχή του συντεταγμένου X. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Λαμβάνει ή ορίζει την κλίμακα των συντεταγμένων X και Y. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Λαμβάνει ή ορίζει την αρχή του συντεταγμένου Y. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Λαμβάνει ή ορίζει την αρχή του συντεταγμένου Z. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Λαμβάνει ή ορίζει την κλίμακα του συντεταγμένου Z. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Δημιουργεί νέο `FileGdbCoordinatePrecisionGrid` ώστε όλες οι τιμές μέσα σε ένα ορθογώνιο να είναι αντιπροσωπευτικές. |

## Σχόλια

Το πλέγμα ακρίβειας συντεταγμένων ορίζει το έγκυρο πεδίο και την ανάλυση των συντεταγμένων στο επίπεδο FileGDB. Η αρχή ορίζει τη Διαδρομή προς το πλέγμα ακρίβειας συντεταγμένων στο χώρο. Η κλίμακα ορίζει την ανάλυση (όσο μεγαλύτερη η κλίμακα, τόσο πιο ακριβείς τιμές γράφονται). Το πλέγμα ακρίβειας καθορίζει το έγκυρο εύρος τιμών για τις συντεταγμένες:

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

Κάθε συντεταγμένη στο [`VectorLayer`](../../aspose.gis/vectorlayer/) πρέπει να βρίσκεται εντός αυτού του εύρους. Συντεταγμένες που βρίσκονται εκτός του εύρους μπορεί να προκαλέσουν σφάλματα ανάγνωσης αργότερα και θα επεξεργαστούν λανθασμένα από το ArcGIS. Εάν δεν καθορίσετε καμία ιδιότητα (διατηρήστε τις `null`) θα χρησιμοποιηθούν οι προεπιλεγμένες τιμές. Οι προεπιλεγμένες τιμές εξαρτώνται από το [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) του [`VectorLayer`](../../aspose.gis/vectorlayer/). Για γεωγραφικό [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) οι προεπιλογές είναι:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Για προβλεπόμενο [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) οι προεπιλογές είναι:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

όπου `XYTolerance`, `ZTolerance` και `MTolerance` είναι τιμές από το [`FileGdbOptions`](../filegdboptions/).

### Δείτε επίσης

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


