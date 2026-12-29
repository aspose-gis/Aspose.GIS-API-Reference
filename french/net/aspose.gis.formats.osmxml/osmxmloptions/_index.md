---
title: "Classe OsmXmlOptions"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Formats.OsmXml.OsmXmlOptions. Options spécifiques au pilote pour le format OSM XML"
type: docs
weight: 2270
url: /fr/net/aspose.gis.formats.osmxml/osmxmloptions/
---
## OsmXmlOptions class

Options spécifiques au pilote pour le format OSM XML.

```csharp
public class OsmXmlOptions : DriverOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [OsmXmlOptions](osmxmloptions/)() | Créer une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Détermine s'il faut fermer un LinearRing non fermé dans chaque géométrie. La valeur par défaut est `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Détermine s'il faut ajouter un nouveau point au milieu de chaque segment de géométrie. La valeur par défaut est `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Détermine s'il faut supprimer les points proches dans chaque géométrie. La valeur par défaut est `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Détermine la distance pour [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). La valeur par défaut est `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Une tolérance à utiliser pour linéariser les géométries de courbe. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée M lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ReportAllNodes](../../aspose.gis.formats.osmxml/osmxmloptions/reportallnodes/) { get; set; } | Rapporte tous les nœuds en tant qu'entités, même s'ils n'ont aucun tag significatif. |
| [ReportAllWays](../../aspose.gis.formats.osmxml/osmxmloptions/reportallways/) { get; set; } | Rapporte tous les chemins en tant qu'entités, même s'ils n'ont aucun tag significatif ou aucun nœud. |
| [ReportCommonAttributes](../../aspose.gis.formats.osmxml/osmxmloptions/reportcommonattributes/) { get; set; } | Rapporte les attributs OSM courants : visible, version, changeset, timestamp, user et uid. Les attributs courants seront rapportés comme attributs d'entité avec le préfixe "osm_", par ex. osm_user, osm_timestamp, etc. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Détermine s'il faut supprimer les points se trouvant sur le même segment dans chaque géométrie. La valeur par défaut est `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Détermine la distance pour [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). La valeur par défaut est `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Détermine si les géométries doivent être validées lorsqu'elles sont ajoutées à la couche. Si la valeur est `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est appelée pour chaque géométrie lors de son ajout à la couche, et si la validation échoue ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est `false`), une [`GisException`](../../aspose.gis/gisexception/) est levée. |
| [WriteCommonAttributes](../../aspose.gis.formats.osmxml/osmxmloptions/writecommonattributes/) { get; set; } | Écrit les attributs OSM courants : visible, version, changeset, timestamp, user et uid. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Détermine si la transformation d'un polygone ou multipolygone en linestring est autorisée. La valeur par défaut est `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué aux coordonnées X et Y lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée Z lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Voir aussi

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.OsmXml](../../aspose.gis.formats.osmxml/)
* assembly [Aspose.GIS](../../)


