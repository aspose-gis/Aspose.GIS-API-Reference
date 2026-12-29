---
title: "Interface ICurve"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.Geometries.ICurve interface. Une interface pour le type ICurve est une séquence de points"
type: docs
weight: 2760
url: /fr/net/aspose.gis.geometries/icurve/
---
## ICurve interface

Une interface pour le type `ICurve` est une séquence de points.

```csharp
public interface ICurve : IGeometry
```

## Propriétés

| Nom | Description |
| --- | --- |
| [EndPoint](../../aspose.gis.geometries/icurve/endpoint/) { get; } | Renvoie une copie du point final de la courbe. |
| [IsClosed](../../aspose.gis.geometries/icurve/isclosed/) { get; } | Obtient une valeur indiquant si une courbe est fermée. Une courbe est fermée si son point de départ est égal à son point final. |
| [StartPoint](../../aspose.gis.geometries/icurve/startpoint/) { get; } | Renvoie une copie du point de départ de la courbe. |

## Méthodes

| Nom | Description |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icurve/toeditable/)() | Obtient une copie modifiable de cette géométrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry)() | Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry_1)(double) | Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée. |

### Voir aussi

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


