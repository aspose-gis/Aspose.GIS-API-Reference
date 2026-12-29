---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "VectorMapLayer method. Εισάγει το στυλ από τη καθορισμένη συμβολοσειρά Styled Layer Descriptor"
type: docs
weight: 70
url: /el/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Εισάγει στυλ από το συγκεκριμένο Styled Layer Descriptor string.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor. |
| επιλογές | SldImportOptions | Επιλογές εισαγωγής. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| XmlException | Παρουσιάστηκε σφάλμα κατά την ανάλυση του XML. |
| FormatException | Δεν βρέθηκε στυλ SLD στο XML. |

## Σχόλια

Αυτή η μέθοδος αντικαθιστά την τιμή της ιδιότητας [`Symbolizer`](../symbolizer/).

### Δείτε επίσης

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


