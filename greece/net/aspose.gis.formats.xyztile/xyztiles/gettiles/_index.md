---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος XyzTiles. Φορτώνει πλακίδια με βάση το χωρικό πλαίσιο περιορισμού και το επίπεδο ζουμ"
type: docs
weight: 40
url: /el/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Φορτώνει πλακίδια με βάση το χωρικό πλαίσιο ορίων και το επίπεδο ζουμ.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ζουμ | Int32 | Το επίπεδο ζουμ για τη φόρτωση των πλακιδίων. Το υψηλότερο επίπεδο ζουμ είναι 0. Οι περισσότεροι πάροχοι πλακιδίων έχουν περίπου 22 μέγιστα επίπεδα ζουμ. |
| εμβέλεια | Εμβέλεια | Το πλαίσιο περιορισμού για τη φόρτωση των πλακιδίων. Η χωρική αναφορά Wgs84 θα χρησιμοποιηθεί εάν λείπει. |

### Τιμή επιστροφής

Τα πλακίδια ιστού.

### Δείτε επίσης

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


