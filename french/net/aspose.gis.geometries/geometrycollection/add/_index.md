---
title: "GeometryCollection.Add"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode GeometryCollection. Ajoute la géométrie spécifiée à la collection"
type: docs
weight: 110
url: /fr/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Ajoute la géométrie spécifiée à la collection.

```csharp
public void Add(IGeometry geometry)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| géométrie | IGeometry | La géométrie à ajouter. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L’argument est `null`. |
| ArgumentException | La collection n’accepte pas les géométries de ce type. |
| ArgumentException | `[SpatialReferenceSystem](../../igeometry/spatialreferencesystem/) de cette géométrie et [SpatialReferenceSystem](../spatialreferencesystem/) de l'argument ne sont pas `null` et ne sont pas égaux l'un à l'autre. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


