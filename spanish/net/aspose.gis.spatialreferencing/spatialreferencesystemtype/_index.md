---
title: "Enum SpatialReferenceSystemType"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Representa el tipo de sistema de referencia espacial"
type: docs
weight: 4720
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Representa el tipo de sistema de referencia espacial.

```csharp
public enum SpatialReferenceSystemType
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| Unknown | `0` | Valor predeterminado. Puede devolverse desde [`Type`](../spatialreferencesystem/type/) si este es un SRS compuesto con una combinación inválida de SRS subyacentes. Vea [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | El SRS geográfico se basa en longitud angular y latitud angular. El SRS geográfico puede convertirse a [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) mediante el método [`AsGeographic`](../spatialreferencesystem/asgeographic/). |
| Geocentric | `2` | El SRS geocéntrico es un SRS cartesiano tridimensional con origen en el centro de la Tierra. El SRS geocéntrico puede convertirse a [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) mediante el método [`AsGeocentric`](../spatialreferencesystem/asgeocentric/). |
| Projected | `3` | El SRS proyectado se basa en X lineal y Y lineal. Es el resultado de aplicar una proyección a un SRS geográfico. El SRS proyectado puede convertirse a [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) mediante el método [`AsProjected`](../spatialreferencesystem/asprojected/). |
| Vertical | `4` | El SRS vertical describe una coordenada de altura lineal. El SRS vertical puede convertirse a [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) mediante el método [`AsVertical`](../spatialreferencesystem/asvertical/). |
| Local | `5` | El SRS local relaciona coordenadas con algún objeto, distinto de la Tierra. El SRS local puede convertirse a [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) mediante el método [`AsLocal`](../spatialreferencesystem/aslocal/). |

### Ver también

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


