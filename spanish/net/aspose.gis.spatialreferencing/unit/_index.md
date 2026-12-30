---
title: "Clase Unit"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Aspose.Gis.SpatialReferencing.Unit class. Representa la unidad de medida"
type: docs
weight: 4740
url: /es/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Representa la unidad de medida.

```csharp
public class Unit : IdentifiableObject
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Crear una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Obtiene la Unidad que representa grados. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Obtiene la Unidad que representa metros. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Obtiene la Unidad que representa radianes. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si el identificador de este objeto es un identificador EPSG, devuelve su código. De lo contrario, devuelve -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Factor a metro, si es una unidad de longitud, factor a radian, si es una unidad de ángulo. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificador de este objeto identificable. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nombre de este objeto. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Convierte el argumento a la unidad descrita por esta instancia. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Convierte el argumento desde la unidad descrita por esta instancia a radianes o metros. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Devuelve una cadena que representa el objeto actual. |

### Ver también

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


