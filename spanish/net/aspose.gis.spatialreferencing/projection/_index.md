---
title: "Clase Projection"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.SpatialReferencing.Projection. Representa un método de proyección con parámetros que transforma la longitud y latitud a x y."
type: docs
weight: 4690
url: /es/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Representa un método de proyección con parámetros, que transforma (longitud, latitud) a (x, y).

```csharp
public class Projection : IdentifiableObject
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Unidad que se usa para parámetros angulares. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si el identificador de este objeto es un identificador EPSG, devuelve su código. De lo contrario, devuelve -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificador de este objeto identificable. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Unidad que se usa para parámetros lineales. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nombre de este objeto. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Obtiene una colección enumerable de nombres de parámetros proporcionados a esta proyección |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Obtiene el parámetro con el nombre especificado de esta proyección. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | Determina si dos proyecciones son equivalentes. Las proyecciones equivalentes mapean (longitud, latitud) a (x, y) de la misma manera. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Devuelve una cadena que representa el objeto actual. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Obtiene el parámetro con el nombre especificado de esta proyección. Si no existe tal parámetro, devuelve `null`. |

### Ver también

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


