---
title: "Map.Extent"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Map property. Καθορίζει τα όρια του χάρτη για απόδοση. Εάν οριστεί σε null, το εύρος υπολογίζεται κατά την απόδοση ώστε να περιλαμβάνει όλα τα γεωμετρικά στοιχεία σε όλα τα επίπεδα."
type: docs
weight: 40
url: /el/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Καθορίζει τα όρια του χάρτη για απόδοση. Εάν οριστεί σε `null`, η έκταση υπολογίζεται κατά την απόδοση ώστε να περιλαμβάνει όλες τις γεωμετρίες σε όλα τα επίπεδα.

```csharp
public Extent Extent { get; set; }
```

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) είναι `false`.[`Width`](../../../aspose.gis/extent/width/) είναι μικρότερο ή ίσο με μηδέν.[`Height`](../../../aspose.gis/extent/height/) είναι μικρότερο ή ίσο με μηδέν.[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) είναι `null`. |

## Σχόλια

Εάν το σύστημα αναφοράς χώρου του εύρους δεν είναι ίσο με το σύστημα αναφοράς χώρου του χάρτη, το εύρος μετασχηματίζεται στο στοχευόμενο σύστημα αναφοράς χώρου κατά την απόδοση.

### Δείτε επίσης

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


