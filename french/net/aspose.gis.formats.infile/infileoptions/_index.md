---
title: "Classe InFileOptions"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Formats.InFile.InFileOptions. Options spécifiques au pilote pour la couche InFile"
type: docs
weight: 2000
url: /fr/net/aspose.gis.formats.infile/infileoptions/
---
## InFileOptions class

Options spécifiques au pilote pour la couche InFile.

```csharp
public class InFileOptions : DriverOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [InFileOptions](infileoptions/)() | Créer une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.infile/infileoptions/arrayasstring/) { get; set; } | Indique s'il faut exposer les tableaux JSon de chaînes, d'entiers ou de réels sous forme de chaîne. |
| [AttributesSkip](../../aspose.gis.formats.infile/infileoptions/attributesskip/) { get; set; } | contrôle la traduction des attributs : oui - ignorer tous les attributs |
| [AutoId](../../aspose.gis.formats.infile/infileoptions/autoid/) { get; set; } | Générer automatiquement les identifiants |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Détermine s'il faut fermer un LinearRing non fermé dans chaque géométrie. La valeur par défaut est `false`. |
| [CountOfFeatureInPart](../../aspose.gis.formats.infile/infileoptions/countoffeatureinpart/) { get; set; } | Nombre maximal d'entités dans chaque partie du fichier |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Détermine s'il faut ajouter un nouveau point au milieu de chaque segment de géométrie. La valeur par défaut est `false`. |
| [DateAsString](../../aspose.gis.formats.infile/infileoptions/dateasstring/) { get; set; } | Indique s'il faut exposer les dates/heures/date-heure JSon sous forme de chaîne. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Détermine s'il faut supprimer les points proches dans chaque géométrie. La valeur par défaut est `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Détermine la distance pour [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). La valeur par défaut est `0`. |
| [GeometryAsCollection](../../aspose.gis.formats.infile/infileoptions/geometryascollection/) { get; set; } | contrôle la traduction des géométries : oui - encapsuler les géométries avec le type GeometryCollection |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Une tolérance à utiliser pour linéariser les géométries de courbe. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée M lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.infile/infileoptions/nestedpropertiesseparator/) { get; set; } | Obtient ou définit une chaîne utilisée pour séparer les composants des attributs imbriqués. La valeur par défaut est "_". |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Détermine s'il faut supprimer les points se trouvant sur le même segment dans chaque géométrie. La valeur par défaut est `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Détermine la distance pour [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). La valeur par défaut est `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Détermine si les géométries doivent être validées lorsqu'elles sont ajoutées à la couche. Si la valeur est `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est appelée pour chaque géométrie lors de son ajout à la couche, et si la validation échoue ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est `false`), une [`GisException`](../../aspose.gis/gisexception/) est levée. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Détermine si la transformation d'un polygone ou multipolygone en linestring est autorisée. La valeur par défaut est `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.infile/infileoptions/writeunsetattribute/) { get; set; } | Indique s'il faut écrire les attributs non définis en ajoutant la valeur 'null' |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué aux coordonnées X et Y lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée Z lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Voir aussi

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.InFile](../../aspose.gis.formats.infile/)
* assembly [Aspose.GIS](../../)


