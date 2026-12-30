---
title: "Projection.GetParameterValue"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Projection método. Obtiene el parámetro con el nombre especificado de esta proyección"
type: docs
weight: 40
url: /es/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Obtiene el parámetro con el nombre especificado de esta proyección.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre del parámetro. |
| type | ParameterType | Tipo de parámetro. Define el factor de unidad que se aplicará: si el tipo es Linear entonces [`LinearParametersUnit`](../linearparametersunit/) se aplicará y el resultado estará en metros. si el tipo es Angular entonces [`AngularParametersUnit`](../angularparametersunit/) se aplicará y el resultado estará en radianes. si el tipo es Other el valor del parámetro se devolverá 'as is'. |

### Valor devuelto

Parámetro con el nombre especificado.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es nulo. |
| InvalidOperationException | No hay ningún parámetro con este nombre. |

### Ver también

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


