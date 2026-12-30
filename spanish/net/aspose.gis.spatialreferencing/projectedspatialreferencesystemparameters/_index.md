---
title: "Clase ProjectedSpatialReferenceSystemParameters"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters. Parámetros para crear un SRS proyectado. Algunos de los parámetros tienen valores predeterminados. Algunos parámetros tienen valores predeterminados razonables, por lo que no tienes que asignar solo esos. Si asignas null a esos parámetros se utilizará un valor predeterminado. ProjectionMethodName y Base no tienen valores predeterminados; debes asignar algún valor no null a estas propiedades."
type: docs
weight: 4680
url: /es/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Parámetros para crear un SRS proyectado. Algunos de los parámetros tienen valores predeterminados. Algunos parámetros tienen valores predeterminados razonables, por lo que no tienes que asignar solo esos. Si asignas `null` a esos parámetros, se utilizará un valor predeterminado. [`ProjectionMethodName`](./projectionmethodname/) y [`Base`](./base/) no tienen valores predeterminados; debes asignar algún valor no `null` a estas propiedades.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Crea una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Orden de ejes. Por defecto es XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | SRS geográfico base (SRS al que se aplica la proyección). DEBES establecer esta propiedad a un valor no `null` para crear un SRS válido; esta propiedad no tiene ningún valor predeterminado. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Unidades a usar en este SRS. Por defecto es [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Nombre del SRS proyectado. Por defecto es "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Identificador del método de proyección. No hay valor predeterminado; puedes establecer este parámetro a un valor no `null` si deseas adjuntar un identificador a la proyección. Si lo haces, depende de ti garantizar que el identificador sea coherente con el nombre del método de proyección (el nombre del método de proyección no cambiará cuando establezcas esta propiedad). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Nombre del método de proyección. No hay valor predeterminado y DEBES establecer este parámetro a un valor no `null`, ya que un SRS proyectado sin nombre de proyección es inútil. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | Eje que describe la dimensión X (horizontal). Por defecto es el eje con dirección este. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Eje que describe la dimensión Y (vertical). Por defecto es el eje con dirección norte. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Añade un parámetro de proyección a este SRS. Si ya se había añadido un parámetro con ese nombre, se actualiza. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Obtiene el parámetro de proyección con el nombre especificado. |

### Ver también

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


