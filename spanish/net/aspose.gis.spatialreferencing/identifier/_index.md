---
title: "Clase Identifier"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.SpatialReferencing.Identifier. Representa un identificador, una referencia a la descripción externa de un objeto. Si creas un SRS a partir de WKT, Identifier corresponde a la palabra clave AUTHORITY."
type: docs
weight: 4610
url: /es/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Representa un identificador - una referencia a la descripción externa de un objeto. Si creas un SRS a partir de WKT, `Identifier` corresponde a la palabra clave "AUTHORITY".

```csharp
public class Identifier : IEquatable<Identifier>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Identifier](identifier/)(string, string) | Crear una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Un nombre de autoridad que proporcionó un [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/). |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Una forma única de representar un objeto dentro de un [`AuthorityName`](./authorityname/). |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Crea un nuevo Identifier que representa un identificador EPSG con el código *epsgCode*. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Indica si el objeto actual es igual a otro objeto del mismo tipo. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Determina si el objeto especificado es igual al objeto actual. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Si este objeto representa un identificador EPSG válido (p. ej., el nombre de autoridad es "EPSG" y el identificador único de autoridad es un entero) - devuélvelo. De lo contrario, devuelve -1. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Sirve como la función hash predeterminada. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Implementa el operador ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Implementa el operador !=. |

## Ejemplos

El sistema de referencia espacial WGS 84 tiene el código EPSG 4326, por lo que podría contener un identificador:

```csharp
new  {  = "EPSG",  = 4326 };
```

El elipsoide WGS 84 tiene el código EPSG 7030, y podría contener un identificador:

```csharp
new  {  = "EPSG",  = 7030 };
```

### Ver también

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


