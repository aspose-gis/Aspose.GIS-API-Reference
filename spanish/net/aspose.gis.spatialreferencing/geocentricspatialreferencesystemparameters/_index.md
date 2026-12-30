---
title: "Clase GeocentricSpatialReferenceSystemParameters"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystemParameters. Parámetros para crear un SRS geocéntrico. Los parámetros tienen valores predeterminados razonables, por lo que solo tendrás que asignar algunos de ellos. Si asignas null a cualquier parámetro se utilizará el valor predeterminado."
type: docs
weight: 4550
url: /es/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/
---
## GeocentricSpatialReferenceSystemParameters class

Parámetros para crear un SRS geocéntrico. Los parámetros tienen valores predeterminados razonables, por lo que solo tendrás que asignar algunos de ellos. Si asignas `null` a cualquier parámetro, se utilizará un valor predeterminado.

```csharp
public class GeocentricSpatialReferenceSystemParameters
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [GeocentricSpatialReferenceSystemParameters](geocentricspatialreferencesystemparameters/)() | El constructor predeterminado. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/axisesorder/) { get; set; } | Orden de los ejes. Por defecto es XYZ. |
| [Datum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/datum/) { get; set; } | Datum del SRS geocéntrico. Por defecto es [`Wgs84`](../geographicdatum/wgs84/). |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/linearunit/) { get; set; } | Unidades a usar en este SRS. Por defecto es [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/name/) { get; set; } | Nombre del SRS geocéntrico. Por defecto es "Unnamed". |
| [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/primemeridian/) { get; set; } | Meridiano principal de este SRS. Por defecto es [`Greenwich`](../primemeridian/greenwich/). |
| [XAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/xaxis/) { get; set; } | Eje del SRS geocéntrico que describe la dimensión 'X' (eje que apunta al meridiano principal). |
| [YAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/yaxis/) { get; set; } | Eje del SRS geocéntrico que describe la dimensión 'Y' (eje que apunta a la izquierda o a la derecha del eje X en el plano ecuatorial). Por defecto es el eje con dirección Este. |
| [ZAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/zaxis/) { get; set; } | Eje del SRS geocéntrico que describe la dimensión 'Z' (eje que apunta al polo norte o sur). Por defecto es el eje con dirección Norte. |

### Ver también

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


