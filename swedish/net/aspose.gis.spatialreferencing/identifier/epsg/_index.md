---
title: "Identifier.Epsg"
second_title: "Aspose.GIS för .NET API-referens"
description: "Identifier method. Skapar en ny Identifier som representerar en EPSG‑identifierare med koden epsgCode"
type: docs
weight: 20
url: /sv/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Skapar en ny Identifierare som representerar EPSG-identifierare med koden *epsgCode*.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| epsgCode | Int32 | Epsg‑kod. |

### Returvärde

Ny identifierare med [`AuthorityName`](../authorityname/) "EPSG" och [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Om *epsgCode* är mindre än 0 – returnera `null`;

### Se även

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


