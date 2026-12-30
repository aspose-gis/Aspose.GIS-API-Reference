---
title: "Clase GeocentricSpatialReferenceSystem"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystem. El SRS geocéntrico es un SRS cartesiano de 3 dimensiones con origen en el centro de la Tierra."
type: docs
weight: 4540
url: /es/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/
---
## GeocentricSpatialReferenceSystem class

El SRS geocéntrico es un SRS cartesiano tridimensional con origen en el centro de la Tierra.

```csharp
public class GeocentricSpatialReferenceSystem : SpatialReferenceSystem
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Devuelve este SRS convertido a [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Usa [`IsCompound`](../spatialreferencesystem/iscompound/) para averiguar si la conversión es posible. |
| override [AsGeocentric](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/asgeocentric/) { get; } | Devuelve esto. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Devuelve este SRS convertido a [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Utilice [`Type`](../spatialreferencesystem/type/) para averiguar si la conversión es posible. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Devuelve este SRS convertido a [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Utilice [`Type`](../spatialreferencesystem/type/) para averiguar si la conversión es posible. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Devuelve este SRS convertido a [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Utilice [`Type`](../spatialreferencesystem/type/) para averiguar si la conversión es posible. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Devuelve este SRS convertido a [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) para averiguar si la conversión es posible. |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/axisesorder/) { get; } | Orden de los ejes en este SRS. Si este SRS no es válido y tiene direcciones de ejes incorrectas, se devuelve Invalid. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/dimensionscount/) { get; } | Devuelve 3, ya que el SRS geocéntrico es siempre tridimensional. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si el identificador de este objeto es un identificador EPSG, devuelve su código. De lo contrario, devuelve -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/geographicdatum/) { get; } | Devuelve el datum geográfico de este SRS. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasgeographicdatum/) { get; } | Devuelve `true`, ya que el SRS geocéntrico siempre tiene datum geográfico. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasprimemeridian/) { get; } | Devuelve `true`, ya que el SRS geocéntrico siempre tiene meridiano principal. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificador de este objeto identificable. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Devuelve si este SRS es compuesto (una unión de dos SRS). Las siguientes combinaciones de SRS en un SRS compuesto se consideran válidas: Geographic SRS + Vertical SRS, en este caso el tipo de SRS compuesto será Geographic. Projected SRS + Vertical SRS, en este caso el tipo de SRS compuesto será Projected. Si la combinación de SRS difiere, el tipo de SRS compuesto será Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Devuelve si este SRS es simple (no una unión de dos SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Lo mismo que [`Validate`](../spatialreferencesystem/validate/), pero no devuelve el mensaje de error. |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/linearunit/) { get; } | Unidad, utilizada en este SRS. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nombre de este objeto. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/primemeridian/) { get; } | Devuelve el meridiano principal de este SRS. |
| override [Type](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/type/) { get; } | Devuelve Geocentric. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crea una transformación de este `SpatialReferenceSystem` a otro `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Devuelve la representación de este SRS como cadena WKT. La cadena WKT resultante coincidirá con la especificación OGC 01-009, usualmente llamada "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getaxis/)(int) | Obtiene [`Axis`](../axis/) que describe la dimensión. |
| override [GetUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getunit/)(int) | Obtiene [`Unit`](../unit/) de la dimensión. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detecta si este SRS es equivalente a otro SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Devuelve una cadena que representa el objeto actual. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crea una transformación de este `SpatialReferenceSystem` a otro `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/validate/)(out string) | Determina si este SRS es válido. Vea [`Validate`](../spatialreferencesystem/validate/) para la descripción de validez. |

### Ver también

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


