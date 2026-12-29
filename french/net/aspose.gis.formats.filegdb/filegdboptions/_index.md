---
title: "Classe FileGdbOptions"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Formats.FileGdb.FileGdbOptions. Options spécifiques au pilote pour le format FileGDB"
type: docs
weight: 1860
url: /fr/net/aspose.gis.formats.filegdb/filegdboptions/
---
## FileGdbOptions class

Options spécifiques au pilote pour le format FileGDB.

```csharp
public sealed class FileGdbOptions : DriverOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [FileGdbOptions](filegdboptions/)() | Créer une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Détermine s'il faut fermer un LinearRing non fermé dans chaque géométrie. La valeur par défaut est `false`. |
| [CoordinatePrecisionGrid](../../aspose.gis.formats.filegdb/filegdboptions/coordinateprecisiongrid/) { get; set; } | Une grille de précision des coordonnées à utiliser dans une nouvelle couche. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Détermine s'il faut ajouter un nouveau point au milieu de chaque segment de géométrie. La valeur par défaut est `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Détermine s'il faut supprimer les points proches dans chaque géométrie. La valeur par défaut est `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Détermine la distance pour [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). La valeur par défaut est `0`. |
| [EnsureValidCoordinatesRange](../../aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/) { get; set; } | Indique si les coordonnées doivent être dans la plage valide. |
| [ExpectedGeometryType](../../aspose.gis.formats.filegdb/filegdboptions/expectedgeometrytype/) { get; set; } | Type de géométrie attendu pour la couche. Si cette option est définie, nous n'autorisons l'ajout que de géométries de ce type. |
| [GeometryFieldName](../../aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/) { get; set; } | Nom du champ géométrie. |
| [HasM](../../aspose.gis.formats.filegdb/filegdboptions/hasm/) { get; set; } | Les géométries de la couche peuvent-elles avoir une coordonnée 'm'. Par défaut, c'est vrai. |
| [HasZ](../../aspose.gis.formats.filegdb/filegdboptions/hasz/) { get; set; } | Les géométries de la couche peuvent-elles avoir une coordonnée 'z'. Par défaut, c'est vrai. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Une tolérance à utiliser pour linéariser les géométries de courbe. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée M lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [MTolerance](../../aspose.gis.formats.filegdb/filegdboptions/mtolerance/) { get; set; } | Tolérance d'accrochage M. |
| [ObjectIdFieldName](../../aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/) { get; set; } | Nom du champ ID d'objet. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Détermine s'il faut supprimer les points se trouvant sur le même segment dans chaque géométrie. La valeur par défaut est `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Détermine la distance pour [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). La valeur par défaut est `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Détermine si les géométries doivent être validées lorsqu'elles sont ajoutées à la couche. Si la valeur est `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est appelée pour chaque géométrie lors de son ajout à la couche, et si la validation échoue ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est `false`), une [`GisException`](../../aspose.gis/gisexception/) est levée. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Détermine si la transformation d'un polygone ou multipolygone en linestring est autorisée. La valeur par défaut est `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué aux coordonnées X et Y lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [XYTolerance](../../aspose.gis.formats.filegdb/filegdboptions/xytolerance/) { get; set; } | Tolérance d'accrochage X et Y. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée Z lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZTolerance](../../aspose.gis.formats.filegdb/filegdboptions/ztolerance/) { get; set; } | Tolérance d'accrochage Z. |

### Voir aussi

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


