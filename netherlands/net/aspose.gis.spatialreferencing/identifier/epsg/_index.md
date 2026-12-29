---
title: "Identifier.Epsg"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Identifier-methode. Maakt een nieuwe Identifier die een EPSG-identificatie met code epsgCode vertegenwoordigt"
type: docs
weight: 20
url: /nl/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Maakt een nieuwe Identifier die een EPSG‑identifier met code *epsgCode* vertegenwoordigt.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| epsgCode | Int32 | Epsg-code. |

### Retourwaarde

Nieuwe identifier met [`AuthorityName`](../authorityname/) "EPSG" en [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Als *epsgCode* kleiner is dan 0, retourneer `null`;

### Zie ook

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


