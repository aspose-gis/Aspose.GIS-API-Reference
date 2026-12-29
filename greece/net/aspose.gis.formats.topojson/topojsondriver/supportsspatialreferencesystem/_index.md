---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "TopoJsonDriver method. Καθορίζει εάν το καθορισμένο σύστημα αναφοράς χώρου υποστηρίζεται από τον οδηγό"
type: docs
weight: 60
url: /el/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Καθορίζει εάν το καθορισμένο σύστημα αναφοράς χώρου υποστηρίζεται από τον οδηγό.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου. |

### Τιμή επιστροφής

Τιμή Boolean, που υποδεικνύει εάν το καθορισμένο σύστημα αναφοράς χώρου υποστηρίζεται από τον οδηγό.

## Σχόλια

Για το TopoJSON, το μόνο υποστηριζόμενο σύστημα αναφοράς χώρου είναι 'null', επειδή δεν υπάρχει τρόπος να αποθηκευτούν πληροφορίες συστήματος αναφοράς χώρου σε αρχείο TopoJSON και η προδιαγραφή TopoJSON δεν καθορίζει ποιο είναι το σύστημα αναφοράς χώρου των γεωμετριών σε αρχείο TopoJSON.

### Δείτε επίσης

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


