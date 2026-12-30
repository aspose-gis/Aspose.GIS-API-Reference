---
title: "Projection.TryGetParameterValue"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Projection método. Obtiene el parámetro con el nombre especificado de esta proyección. Si no existe tal parámetro devuelve null"
type: docs
weight: 60
url: /es/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Obtiene el parámetro con el nombre especificado de esta proyección. Si no existe tal parámetro, devuelve `null`.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre del parámetro. |
| type | ParameterType | Tipo de parámetro. Define el factor de unidad que se aplicará: si el tipo es Linear entonces [`LinearParametersUnit`](../linearparametersunit/) se aplicará y el resultado estará en metros. si el tipo es Angular entonces [`AngularParametersUnit`](../angularparametersunit/) se aplicará y el resultado estará en radianes. si el tipo es Other el valor del parámetro se devolverá 'as is'. |

### Valor devuelto

Parámetro con el nombre especificado o `null` si no está presente.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es nulo. |

### Ver también

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


