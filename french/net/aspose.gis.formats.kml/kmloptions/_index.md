---
title: "Classe KmlOptions"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Formats.Kml.KmlOptions. Options spécifiques au pilote pour le format KML"
type: docs
weight: 2050
url: /fr/net/aspose.gis.formats.kml/kmloptions/
---
## KmlOptions class

Options spécifiques au pilote pour le format KML.

```csharp
public class KmlOptions : DriverOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [KmlOptions](kmloptions/)() | Créer une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [AltitudeMode](../../aspose.gis.formats.kml/kmloptions/altitudemode/) { get; set; } | Vous permet de spécifier les AltitudeModes à utiliser pour les géométries KML |
| [AutoId](../../aspose.gis.formats.kml/kmloptions/autoid/) { get; set; } | Générer automatiquement les identifiants |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Détermine s'il faut fermer un LinearRing non fermé dans chaque géométrie. La valeur par défaut est `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Détermine s'il faut ajouter un nouveau point au milieu de chaque segment de géométrie. La valeur par défaut est `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Détermine s'il faut supprimer les points proches dans chaque géométrie. La valeur par défaut est `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Détermine la distance pour [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). La valeur par défaut est `0`. |
| [DocumentId](../../aspose.gis.formats.kml/kmloptions/documentid/) { get; set; } | Utilisé pour spécifier l'identifiant du nœud racine 'Document' |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Une tolérance à utiliser pour linéariser les géométries de courbe. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée M lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Détermine s'il faut supprimer les points se trouvant sur le même segment dans chaque géométrie. La valeur par défaut est `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Détermine la distance pour [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). La valeur par défaut est `0`. |
| [SymbolToReplaceInvalidChars](../../aspose.gis.formats.kml/kmloptions/symboltoreplaceinvalidchars/) { get; set; } | Détermine quel symbole sera utilisé pour remplacer les caractères invalides lors de la lecture. Le remplacement est ignoré si la valeur est '\0'. Par défaut, la valeur est le caractère '\0'. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Détermine si les géométries doivent être validées lorsqu'elles sont ajoutées à la couche. Si la valeur est `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est appelée pour chaque géométrie lors de son ajout à la couche, et si la validation échoue ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) est `false`), une [`GisException`](../../aspose.gis/gisexception/) est levée. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Détermine si la transformation d'un polygone ou multipolygone en linestring est autorisée. La valeur par défaut est `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué aux coordonnées X et Y lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) qui sera appliqué à la coordonnée Z lorsque les géométries sont ajoutées au [`VectorLayer`](../../aspose.gis/vectorlayer/) ou lorsqu'elles sont lues depuis le [`VectorLayer`](../../aspose.gis/vectorlayer/). La valeur par défaut est [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Voir aussi

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Kml](../../aspose.gis.formats.kml/)
* assembly [Aspose.GIS](../../)


