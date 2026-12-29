---
title: "Classe DatabaseDriverOptions"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.DatabaseDriverOptions. Options pour un DatabaseDriver"
type: docs
weight: 1420
url: /fr/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

Options pour un [`DatabaseDriver`](../databasedriver/).

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Propriétés

| Nom | Description |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Détermine s'il faut fermer un LinearRing non fermé dans chaque géométrie. La valeur par défaut est `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Détermine s'il faut ajouter un nouveau point au milieu de chaque segment de géométrie. La valeur par défaut est `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Détermine s'il faut supprimer les points proches dans chaque géométrie. La valeur par défaut est `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Détermine la distance pour [`DeleteNearPoints`](../driveroptions/deletenearpoints/). Valeur par défaut `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Une tolérance à utiliser pour linéariser les géométries de courbe. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) qui sera appliqué à la coordonnée M lorsque les géométries sont ajoutées au [`VectorLayer`](../vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../vectorlayer/). La valeur par défaut est [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Détermine s'il faut supprimer les points se trouvant sur le même segment dans chaque géométrie. La valeur par défaut est `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Détermine la distance pour [`SimplifySegments`](../driveroptions/simplifysegments/). Valeur par défaut `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Détermine comment le SRS des géométries inconnues pour la base de données doit être géré lorsqu'elles sont ajoutées à la couche. La valeur par défaut est ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Détermine si les géométries doivent être validées lorsqu'elles sont ajoutées à la couche. Si défini sur `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est appelé pour chaque géométrie lorsqu'elle est ajoutée à la couche, et si la validation échoue ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est `false`), une [`GisException`](../gisexception/) est levée. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Détermine si la transformation d'un polygone ou multipolygone en linestring est autorisée. La valeur par défaut est `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) qui sera appliqué aux coordonnées X et Y lorsque les géométries sont ajoutées au [`VectorLayer`](../vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../vectorlayer/). La valeur par défaut est [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) qui sera appliqué à la coordonnée Z lorsque les géométries sont ajoutées au [`VectorLayer`](../vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../vectorlayer/). La valeur par défaut est [`Exact`](../precisionmodel/exact/). |

### Voir aussi

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


