---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος RasterLayer. Κόβει το raster layer χρησιμοποιώντας μια μορφή σχήματος και μάσκα ζώνης"
type: docs
weight: 110
url: /el/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Κόβει τη στρώση raster χρησιμοποιώντας μορφή σχήματος (και μάσκα ζώνης).

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| γεωμετρία | IGeometry | Η Geometry αντιπροσωπεύει τη μορφή σχήματος. |
| μάσκες | Double[] | Μάσκα για το στρώμα κοπής |

### Τιμή επιστροφής

Η περικομμένη στρώση ραστερ. Εάν δεν βρεθούν τομές, επιστρέφει `null`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα δεν μπορεί να είναι null. Όνομα παραμέτρου: geometry. |
| NotSupportedException | Το όρισμα δεν μπορεί να διαφέρει από πολύγωνο ή επιφάνεια. Όνομα παραμέτρου: geometry. |
| InvalidOperationException | Η αρχική στρώση δεν μπορεί να είναι άλλη CropRasterLayer. |
| [GisException](../../../aspose.gis/gisexception/) | Σφάλμα κατά την περικοπή της στρώσης. |

### Δείτε επίσης

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Κόβει τη στρώση raster χρησιμοποιώντας μάσκα ζώνης).

```csharp
public RasterLayer Crop(double[] masks)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| μάσκες | Double[] | Μάσκα για το στρώμα κοπής |

### Τιμή επιστροφής

Η περικομμένη στρώση ραστερ. Εάν δεν βρεθούν τομές, επιστρέφει `null`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException |  |

### Δείτε επίσης

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


