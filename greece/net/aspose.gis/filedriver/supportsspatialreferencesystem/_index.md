---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FileDriver. Καθορίζει εάν το καθορισμένο σύστημα αναφοράς χώρου υποστηρίζεται από τον οδηγό"
type: docs
weight: 100
url: /el/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Καθορίζει εάν το καθορισμένο σύστημα αναφοράς χώρου υποστηρίζεται από τον οδηγό.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου. |

### Τιμή επιστροφής

Τιμή Boolean, που υποδεικνύει εάν το καθορισμένο σύστημα αναφοράς χώρου υποστηρίζεται από τον οδηγό. Η τιμή `null` θεωρείται υποστηριζόμενη από οποιονδήποτε οδηγό.

## Σχόλια

Εάν το σύστημα αναφοράς χώρου δεν υποστηρίζεται και το περάσετε στη μέθοδο [`CreateLayer`](../createlayer/), θα εξαχθεί μια εξαίρεση NotSupportedException.

### Δείτε επίσης

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


