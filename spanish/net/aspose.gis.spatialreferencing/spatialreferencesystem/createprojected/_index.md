---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystem. Crear SRS proyectado a partir de parámetros personalizados"
type: docs
weight: 380
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Cree un SRS proyectado a partir de parámetros personalizados.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| parámetros | ProjectedSpatialReferenceSystemParameters | Parámetros desde los cuales crear. |
| identificador | Identificador | Identificador que se adjuntará al SRS. Adjuntar un Identificador no modificará otros parámetros del SRS. Depende de ti asegurar la consistencia del identificador y los parámetros del SRS. |

### Valor devuelto

Nuevo SRS proyectado.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | El SRS base en los parámetros es `null`. El método de proyección en los parámetros es `null`. |

### Ver también

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


