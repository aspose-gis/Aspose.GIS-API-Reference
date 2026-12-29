---
title: "Identifier.Epsg"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Identifier. Crea un nuovo Identifier che rappresenta un identificatore EPSG con il codice epsgCode"
type: docs
weight: 20
url: /it/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Crea un nuovo Identifier che rappresenta un identificatore EPSG con codice *epsgCode*.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| epsgCode | Int32 | Codice Epsg. |

### Valore di ritorno

Nuovo identificatore con [`AuthorityName`](../authorityname/) "EPSG" e [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Se *epsgCode* è minore di 0 - restituisce `null`;

### Vedi anche

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


