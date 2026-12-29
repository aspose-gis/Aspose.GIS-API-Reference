---
title: "Structure Measurement"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Structure Aspose.Gis.Rendering.Measurement. Un nombre qui indique une mesure de rendu"
type: docs
weight: 4190
url: /fr/net/aspose.gis.rendering/measurement/
---
## Measurement structure

Un nombre qui indique une mesure de rendu.

```csharp
public struct Measurement
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Measurement](measurement/)(double, Unit) | Crée une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| static [Zero](../../aspose.gis.rendering/measurement/zero/) { get; } | Une mesure de longueur nulle. |
| [Unit](../../aspose.gis.rendering/measurement/unit/) { get; } | Une unité de mesure. |
| [Value](../../aspose.gis.rendering/measurement/value/) { get; } | Un nombre qui indique la longueur de la mesure. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Inches](../../aspose.gis.rendering/measurement/inches/)(double) | Renvoie une nouvelle instance de `Measurement` qui représente la longueur en pouces. |
| static [MapUnits](../../aspose.gis.rendering/measurement/mapunits/)(double) | Renvoie une nouvelle instance de `Measurement` qui représente la longueur en unités de référence spatiale des cartes. |
| static [MetersOnEarth](../../aspose.gis.rendering/measurement/metersonearth/)(double) | Renvoie une nouvelle instance de `Measurement` qui représente la longueur en mètres sur la Terre. |
| static [Millimeters](../../aspose.gis.rendering/measurement/millimeters/)(double) | Renvoie une nouvelle instance de `Measurement` qui représente la longueur en millimètres. |
| static [Pixels](../../aspose.gis.rendering/measurement/pixels/)(double) | Renvoie une nouvelle instance de `Measurement` qui représente la longueur en pixels. |
| static [Points](../../aspose.gis.rendering/measurement/points/)(double) | Renvoie une nouvelle instance de `Measurement` qui représente la longueur en points. |
| override [ToString](../../aspose.gis.rendering/measurement/tostring/)() | Renvoie cette instance convertie en chaîne. |
| [operator /](../../aspose.gis.rendering/measurement/op_division/) | Diviser la mesure par un facteur. |
| [implicit operator](../../aspose.gis.rendering/measurement/op_implicit/) | Renvoie une nouvelle instance de `Measurement` qui représente la longueur en pixels. |
| [operator *](../../aspose.gis.rendering/measurement/op_multiply/) | Multiplie la mesure par un facteur. |

### Voir aussi

* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


