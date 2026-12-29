---
title: "Identifier.Epsg"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Identifier. Δημιουργεί νέο Identifier που αντιπροσωπεύει αναγνωριστικό EPSG με κωδικό epsgCode"
type: docs
weight: 20
url: /el/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Δημιουργεί νέο Identifier που αντιπροσωπεύει αναγνωριστικό EPSG με κωδικό *epsgCode*.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| epsgCode | Int32 | Κωδικός Epsg. |

### Τιμή επιστροφής

Νέο αναγνωριστικό με [`AuthorityName`](../authorityname/) "EPSG" και [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Εάν το *epsgCode* είναι μικρότερο από 0 - επιστρέψτε `null`;

### Δείτε επίσης

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


