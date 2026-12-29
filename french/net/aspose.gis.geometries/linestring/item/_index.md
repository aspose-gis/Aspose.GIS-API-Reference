---
title: "LineString.Item"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété LineString. Obtient ou définit le IPoint à l'index spécifié"
type: docs
weight: 80
url: /fr/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Obtient ou définit le [`IPoint`](../../ipoint/) à l'index spécifié.

```csharp
public IPoint this[int index] { get; set; }
```

| Paramètre | Description |
| --- | --- |
| indice | L'indice. |

### Property Value

Le [`IPoint`](../../ipoint/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | L'indice est hors limites. |
| ArgumentNullException | La valeur est `null`. |
| ArgumentException | Le point est vide. |
| ArgumentException | `[SpatialReferenceSystem](../../igeometry/spatialreferencesystem/) de cette géométrie et [SpatialReferenceSystem](../spatialreferencesystem/) de l'argument ne sont pas `null` et ne sont pas égaux l'un à l'autre. |

### Voir aussi

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


