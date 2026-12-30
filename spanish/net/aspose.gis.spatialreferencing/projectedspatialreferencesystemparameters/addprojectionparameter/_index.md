---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de ProjectedSpatialReferenceSystemParameters. Añade un parámetro de proyección a este SRS. Si ya se había añadido un parámetro con ese nombre, actualícelo."
type: docs
weight: 100
url: /es/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

Añade un parámetro de proyección a este SRS. Si ya se había añadido un parámetro con ese nombre, se actualiza.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| parameterName | String | Nombre del parámetro de proyección. |
| value | Double | Valor del parámetro. La unidad del valor debe estar en [`LinearUnit`](../linearunit/) o [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) de [`Base`](../base/). |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | *parameterName* es nulo. |

### Ver también

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


