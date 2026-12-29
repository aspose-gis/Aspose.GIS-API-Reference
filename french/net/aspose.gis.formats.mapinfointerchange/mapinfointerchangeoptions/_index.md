---
title: "Classe MapInfoInterchangeOptions"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.Formats.MapInfoInterchange.MapInfoInterchangeOptions class. Options spécifiques au pilote pour le format MapInfo Interchange"
type: docs
weight: 2230
url: /fr/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangeoptions/
---
## MapInfoInterchangeOptions class

Options spécifiques au pilote pour le format MapInfo Interchange.

```csharp
public class MapInfoInterchangeOptions : DriverOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [MapInfoInterchangeOptions](mapinfointerchangeoptions/)() | Créer une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Détermine s'il faut fermer un LinearRing non fermé dans chaque géométrie. La valeur par défaut est `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Détermine s'il faut ajouter un nouveau point au milieu de chaque segment de géométrie. La valeur par défaut est `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Détermine s'il faut supprimer les points proches dans chaque géométrie. La valeur par défaut est `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Détermine la distance pour [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). La valeur par défaut est `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Une tolérance à utiliser pour linéariser les géométries de courbe. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée M lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Détermine s'il faut supprimer les points se trouvant sur le même segment dans chaque géométrie. La valeur par défaut est `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Détermine la distance pour [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). La valeur par défaut est `0`. |
| [TextStringAttribute](../../aspose.gis.formats.mapinfointerchange/mapinfointerchangeoptions/textstringattribute/) { get; set; } | Spécifie le nom de l'attribut qui représente le texte de l'objet graphique 'Text'. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Détermine si les géométries doivent être validées lorsqu'elles sont ajoutées à la couche. Si la valeur est `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est appelée pour chaque géométrie lors de son ajout à la couche, et si la validation échoue ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est `false`), une [`GisException`](../../aspose.gis/gisexception/) est levée. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Détermine si la transformation d'un polygone ou multipolygone en linestring est autorisée. La valeur par défaut est `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué aux coordonnées X et Y lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée Z lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Voir aussi

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../aspose.gis.formats.mapinfointerchange/)
* assembly [Aspose.GIS](../../)


