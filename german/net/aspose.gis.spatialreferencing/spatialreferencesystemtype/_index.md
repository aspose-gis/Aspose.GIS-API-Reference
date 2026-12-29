---
title: "Aufzählung SpatialReferenceSystemType"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Stellt den Typ des räumlichen Referenzsystems dar"
type: docs
weight: 4720
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Stellt den Typ des räumlichen Referenzsystems dar.

```csharp
public enum SpatialReferenceSystemType
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| Unknown | `0` | Standardwert. Kann von [`Type`](../spatialreferencesystem/type/) zurückgegeben werden, wenn dies ein zusammengesetztes SRS mit einer ungültigen Kombination zugrunde liegender SRSs ist. Siehe [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | Geografisches SRS basiert auf Winkel-Länge und Winkel-Breite. Das geografische SRS kann über die Methode [`AsGeographic`](../spatialreferencesystem/asgeographic/) in [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) konvertiert werden. |
| Geocentric | `2` | Geozentrisches SRS ist ein dreidimensionales kartesisches SRS mit Ursprung im Erdmittelpunkt. Das geozentrische SRS kann über die Methode [`AsGeocentric`](../spatialreferencesystem/asgeocentric/) in [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) konvertiert werden. |
| Projected | `3` | Projiziertes SRS basiert auf linearem X und linearem Y. Es ist das Ergebnis der Anwendung einer Projektion auf ein geografisches SRS. Das projizierte SRS kann über die Methode [`AsProjected`](../spatialreferencesystem/asprojected/) in [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) konvertiert werden. |
| Vertical | `4` | Vertikales SRS beschreibt die lineare Höhenkoordinate. Das vertikale SRS kann über die Methode [`AsVertical`](../spatialreferencesystem/asvertical/) in [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) konvertiert werden. |
| Local | `5` | Lokales SRS bezieht Koordinaten auf ein bestimmtes Objekt, nicht auf die Erde. Das lokale SRS kann über die Methode [`AsLocal`](../spatialreferencesystem/aslocal/) in [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) konvertiert werden. |

### Siehe auch

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


