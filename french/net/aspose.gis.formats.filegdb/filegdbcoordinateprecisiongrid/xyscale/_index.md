---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "FileGdbCoordinatePrecisionGrid propriété. Obtient ou définit l'échelle des coordonnées X et Y. Si définie à null la valeur par défaut est utilisée"
type: docs
weight: 60
url: /fr/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Obtient ou définit l'échelle des coordonnées X et Y. Si elle est définie sur `null`, la valeur par défaut est utilisée.

```csharp
public double? XYScale { get; set; }
```

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | L'argument n'est pas positif. |

## Remarques

La valeur par défaut est `1e9` pour [`VectorLayer`](../../../aspose.gis/vectorlayer/) avec le système de référence spatiale géographique [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) et `XYScale = 1 / XYTolerance * 10` pour [`VectorLayer`](../../../aspose.gis/vectorlayer/) avec le système de référence spatiale projeté [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/).

### Voir aussi

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


