---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "FileGdbCoordinatePrecisionGrid ιδιότητα. Λαμβάνει ή ορίζει την κλίμακα των συντεταγμένων X και Y. Εάν οριστεί σε null, χρησιμοποιείται η προεπιλογή."
type: docs
weight: 60
url: /el/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Λαμβάνει ή ορίζει την κλίμακα των συντεταγμένων X και Y. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή.

```csharp
public double? XYScale { get; set; }
```

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Το όρισμα δεν είναι θετικό. |

## Σχόλια

Η προεπιλεγμένη τιμή είναι `1e9` για [`VectorLayer`](../../../aspose.gis/vectorlayer/) με γεωγραφικό [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) και `XYScale = 1 / XYTolerance * 10` για [`VectorLayer`](../../../aspose.gis/vectorlayer/) με προβολικό [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/).

### Δείτε επίσης

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


