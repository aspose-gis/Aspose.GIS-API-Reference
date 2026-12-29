---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing-Namespace stellt Klassen für die Arbeit mit räumlichen Referenzen und Koordinatenreferenzsystemen bereit."
type: docs
weight: 750
url: /de/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` Namespace stellt Klassen zur Arbeit mit räumlichen Referenzen (Koordinatenreferenzsystemen) bereit.

## Klassen

| Klasse | Beschreibung |
| --- | --- |
| [Axis](./axis/) | Eine Achse beschreibt eine Dimension des SRS. |
| [BursaWolfParameters](./bursawolfparameters/) | Klasse, die Parameter der Bursa‑Wolf‑Formel enthält, um zu einem anderen Datum zu transformieren. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | Ein zusammengesetztes SRS vereint zwei zugrunde liegende SRS, von denen keines zusammengesetzt sein kann. |
| [Ellipsoid](./ellipsoid/) | Ein Ellipsoid stellt ein Ellipsoid dar, das die Erde annähert. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | Ein geozentrisches SRS ist ein dreidimensionales kartesisches SRS mit Ursprung im Erdmittelpunkt. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Parameter zur Erstellung eines geozentrischen SRS. Die Parameter haben vernünftige Standardwerte, sodass Sie nur einige von ihnen zuweisen müssen. Wenn Sie `null` einem Parameter zuweisen, wird ein Standardwert verwendet. |
| [GeographicDatum](./geographicdatum/) | Ein geographisches Datum verknüpft Längen- und Breitengrad mit einem bestimmten Ort auf der Erde. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Ein geographisches SRS ist ein SRS, das auf Längen- und Breitengrad basiert. Ein geographisches SRS kann zweidimensional oder dreidimensional sein. Wenn ein geographisches SRS dreidimensional ist, dann ist es tatsächlich ein zusammengesetztes SRS aus einem zweidimensionalen SRS und einem vertikalen SRS. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Parameter zur Erstellung eines geographischen SRS. Die Parameter haben vernünftige Standardwerte, sodass Sie nur einige von ihnen zuweisen müssen. Wenn Sie `null` einem Parameter zuweisen, wird ein Standardwert verwendet. |
| [IdentifiableObject](./identifiableobject/) | Stellt ein Objekt dar, das einen EPSG‑Code und einen Namen haben kann. |
| [Identifier](./identifier/) | Stellt einen Bezeichner dar – eine Referenz zur externen Beschreibung eines Objekts. Wenn Sie ein SRS aus WKT erstellen, entspricht [`Identifier`](../aspose.gis.spatialreferencing/identifier/) dem Schlüsselwort "AUTHORITY". |
| [LocalDatum](./localdatum/) | Gibt die Methode an, die für Messungen im lokalen räumlichen Referenzsystem verwendet wird. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | Lokales SRS bezieht sich auf Koordinaten eines Objekts, nicht der Erde. |
| [PrimeMeridian](./primemeridian/) | Der Nullmeridian stellt einen Meridian dar, bei dem die Länge auf 0 definiert ist. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | Ein projiziertes SRS ist das Ergebnis der Anwendung einer Projektion auf ein geographisches SRS. Ein projiziertes SRS kann zweidimensional oder dreidimensional sein. Wenn ein projiziertes SRS dreidimensional ist, dann ist es tatsächlich ein zusammengesetztes SRS aus einem zweidimensionalen projizierten SRS und einem eindimensionalen vertikalen SRS. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Parameter zur Erstellung eines projizierten SRS. Einige Parameter haben Standardwerte. Einige Parameter haben vernünftige Standardwerte, sodass Sie nicht nur diese zuweisen müssen. Wenn Sie `null` diesen Parametern zuweisen, wird ein Standardwert verwendet. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) und [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) haben keine Standardwerte – Sie müssen diesen Eigenschaften einen nicht `null`‑Wert zuweisen. |
| [Projection](./projection/) | Stellt eine Projektionsmethode mit Parametern dar, die (Länge, Breite) nach (x, y) transformiert. |
| [SpatialReferenceSystem](./spatialreferencesystem/) | Das räumliche Referenzsystem ordnet Koordinaten Orten auf der Erde zu. Es gibt verschiedene Arten von SRS, siehe [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). Außerdem kann, wenn der Typ des SRS geografisch oder projiziert ist, das SRS zusammengesetzt oder einfach sein, siehe [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | Die Transformation des räumlichen Referenzsystems transformiert Geometrien vom Quell‑räumlichen Referenzsystem zum Ziel‑räumlichen Referenzsystem. |
| [TransformationException](./transformationexception/) | Eine Transformationsausnahme wird ausgelöst, wenn ein Fehler während der Transformation einer Koordinate oder während der Erstellung der Transformation auftritt. |
| [Unit](./unit/) | Stellt die Maßeinheit dar. |
| [VerticalDatum](./verticaldatum/) | Gibt die für vertikale Messungen verwendete Methode an. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | Vertikales SRS ist ein eindimensionales SRS, das Höhenkoordinaten beschreibt. |
## Aufzählung

| Aufzählung | Beschreibung |
| --- | --- |
| [AxisDirection](./axisdirection/) | Die Achsenrichtung definiert die Richtung, in die die Achse zeigt. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Stellt die Reihenfolge der Achsen im geozentrischen SRS dar. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Stellt die Reihenfolge der Achsen im geografischen SRS dar. |
| [ParameterType](./parametertype/) | Bestimmt den Typ des Parameters in [`Projection`](../aspose.gis.spatialreferencing/projection/). |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Stellt die Reihenfolge der Achsen im geografischen SRS dar. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Stellt den Typ des räumlichen Referenzsystems dar. |


