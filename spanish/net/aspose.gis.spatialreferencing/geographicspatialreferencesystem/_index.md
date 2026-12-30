---
title: "Clase GeographicSpatialReferenceSystem"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem class. Un SRS geográfico es un SRS que se basa en longitud y latitud. Un SRS geográfico puede ser bidimensional o tridimensional. Si el SRS geográfico es tridimensional, entonces es en realidad un SRS compuesto de un SRS bidimensional y un SRS vertical."
type: docs
weight: 4580
url: /es/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

Un SRS geográfico es un SRS que se basa en la longitud y latitud. Un SRS geográfico puede ser bidimensional o tridimensional. Si el SRS geográfico es tridimensional, entonces en realidad es un SRS compuesto de un SRS bidimensional y un SRS vertical.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Unidad, utilizada para dimensiones angulares, en este SRS. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Devuelve este SRS convertido a [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Usa [`IsCompound`](../spatialreferencesystem/iscompound/) para averiguar si la conversión es posible. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Devuelve este SRS convertido a [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) para averiguar si la conversión es posible. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | Devuelve esto. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Devuelve este SRS convertido a [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Utilice [`Type`](../spatialreferencesystem/type/) para averiguar si la conversión es posible. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Devuelve este SRS convertido a [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Utilice [`Type`](../spatialreferencesystem/type/) para averiguar si la conversión es posible. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Devuelve este SRS convertido a [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) para averiguar si la conversión es posible. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | Orden de los ejes en este SRS. Si este SRS no es válido y tiene direcciones de ejes incorrectas, se devuelve Invalid. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | Devuelve el recuento de dimensiones en este SRS. Para un SRS geográfico esto puede ser: dos - si es un único SRS geográfico. tres - si es un SRS compuesto, que consiste en un único SRS geográfico bidimensional y un SRS vertical, que añade la tercera dimensión. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si el identificador de este objeto es un identificador EPSG, devuelve su código. De lo contrario, devuelve -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Devuelve el datum geográfico de este SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | Devuelve `true`, ya que los SRS geográficos siempre tienen meridiano principal. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | Devuelve `true`, ya que los SRS geográficos siempre tienen meridiano principal. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificador de este objeto identificable. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Devuelve si este SRS es compuesto (una unión de dos SRS). Las siguientes combinaciones de SRS en un SRS compuesto se consideran válidas: Geographic SRS + Vertical SRS, en este caso el tipo de SRS compuesto será Geographic. Projected SRS + Vertical SRS, en este caso el tipo de SRS compuesto será Projected. Si la combinación de SRS difiere, el tipo de SRS compuesto será Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Devuelve si este SRS es simple (no una unión de dos SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Lo mismo que [`Validate`](../spatialreferencesystem/validate/), pero no devuelve el mensaje de error. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nombre de este objeto. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Devuelve el meridiano principal de este SRS. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Devuelve Geographic. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crea una transformación de este `SpatialReferenceSystem` a otro `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Devuelve la representación de este SRS como cadena WKT. La cadena WKT resultante coincidirá con la especificación OGC 01-009, usualmente llamada "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Obtiene [`Axis`](../axis/) que describe la dimensión. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Obtiene [`Unit`](../unit/) de la dimensión. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detecta si este SRS es equivalente a otro SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Devuelve una cadena que representa el objeto actual. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crea una transformación de este `SpatialReferenceSystem` a otro `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Determina si este SRS es válido. |

### Ver también

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


