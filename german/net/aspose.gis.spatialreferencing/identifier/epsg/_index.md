---
title: "Identifier.Epsg"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Identifier-Methode. Erstellt einen neuen Identifier, der einen EPSG‑Identifier mit dem Code epsgCode darstellt."
type: docs
weight: 20
url: /de/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Erstellt einen neuen Identifier, der den EPSG‑Identifier mit dem Code *epsgCode* darstellt.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| epsgCode | Int32 | EPSG‑Code. |

### Rückgabewert

Neuer Identifier mit [`AuthorityName`](../authorityname/) "EPSG" und [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Wenn *epsgCode* kleiner als 0 ist, wird `null` zurückgegeben;

### Siehe auch

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


