---
title: "GeometryCollection.Add"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "GeometryCollection-Methode. Fügt die angegebene Geometrie zur Sammlung hinzu."
type: docs
weight: 110
url: /de/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Fügt die angegebene Geometrie zur Sammlung hinzu.

```csharp
public void Add(IGeometry geometry)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Geometrie | IGeometry | Die hinzuzufügende Geometrie. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Das Argument ist `null`. |
| ArgumentException | Die Sammlung akzeptiert keine Geometrien dieses Typs. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dieser Geometrie und [`SpatialReferenceSystem`](../spatialreferencesystem/) des Arguments sind beide nicht `null` und sind nicht gleich. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


