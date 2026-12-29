---
title: "Interface ICircularString"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Interface Aspose.Gis.Geometries.ICircularString. Une courbe multivertice avec interpolation circulaire entre les points."
type: docs
weight: 2740
url: /fr/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Une courbe à plusieurs sommets avec interpolation circulaire entre les points.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Méthodes

| Nom | Description |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Obtient une copie modifiable de cette géométrie. |

## Remarques

Le `CircularString` se compose d'un ou plusieurs segments d'arc circulaire reliés bout à bout. Les trois premiers points définissent le premier segment. Le premier point est le point de départ de l'arc. Le deuxième point est un point intermédiaire quelconque sur l'arc, autre que le point de départ ou le point d'arrivée. Le troisième point est le point d'arrivée de l'arc. Les arcs suivants sont définis uniquement par leurs points intermédiaires et points d'arrivée, le point de départ étant implicitement défini comme le point d'arrivée du segment précédent.

### Voir aussi

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


