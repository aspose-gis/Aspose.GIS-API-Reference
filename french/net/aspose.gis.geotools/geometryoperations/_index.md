---
title: "Classe GeometryOperations"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.GeoTools.GeometryOperations. La classe d'opérations géométriques fournit des algorithmes de géotraitement supplémentaires pour les géométries"
type: docs
weight: 2490
url: /fr/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

La classe d'opérations géométriques fournit des algorithmes de géotraitement supplémentaires pour les géométries.

```csharp
public static class GeometryOperations
```

## Méthodes

| Nom | Description |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | Construire un diagramme de ligne centrale pour une collection de points (sites) |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | Construire un diagramme de ligne centrale pour un polygone |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | Ferme les segments géométriques dans les anneaux si nécessaire. |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | Créer des points milieux en ajoutant un nouveau point au centre de chaque segment. |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | Supprimer les points qui sont trop proches les uns des autres. |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | Extraire la collection de géométries à partir de la couche |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | Obtenir la longueur de la ligne centrale |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | Obtenir la longueur de la ligne centrale |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | Construire le diagramme "Voronoi" pour une collection de points (sites) |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | Classer la collection de géométries par type en quatre collections (point, ligne, polygone et autre type) |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | Supprimer les points situés sur le même segment. |

## Remarques

Autres algorithmes que vous pouvez trouver dans les méthodes de [`Geometry`](../../aspose.gis.geometries/geometry/)

### Voir aussi

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)


