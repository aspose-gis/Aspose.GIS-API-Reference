---
title: "Identifier.Epsg"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Identifier. Crea un nuevo Identifier que representa un identificador EPSG con el código epsgCode"
type: docs
weight: 20
url: /es/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Crea un nuevo Identifier que representa un identificador EPSG con el código *epsgCode*.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| epsgCode | Int32 | Código Epsg. |

### Valor devuelto

Nuevo identificador con [`AuthorityName`](../authorityname/) "EPSG" y [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Si *epsgCode* es menor que 0, devuelve `null`;

### Ver también

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


