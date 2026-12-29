---
title: "Interface ICompoundCurve"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Interface Aspose.Gis.Geometries.ICompoundCurve. Une courbe qui représente une séquence de courbes contiguës de sorte que les courbes adjacentes sont jointes à leurs points d'extrémité."
type: docs
weight: 2750
url: /fr/net/aspose.gis.geometries/icompoundcurve/
---
## ICompoundCurve interface

Une courbe qui représente une séquence de courbes contiguës de sorte que les courbes adjacentes sont jointes à leurs extrémités.

```csharp
public interface ICompoundCurve : ICurve, IEnumerable<ICurve>, IEquatable<ICompoundCurve>
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Count](../../aspose.gis.geometries/icompoundcurve/count/) { get; } | Obtient le nombre de courbes dans le `ICompoundCurve`. |
| [Item](../../aspose.gis.geometries/icompoundcurve/item/) { get; } | Obtient le [`ICurve`](../icurve/) à l'index spécifié. |

## Méthodes

| Nom | Description |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icompoundcurve/toeditable/)() | Obtient une copie modifiable de cette géométrie. |

### Voir aussi

* interface [ICurve](../icurve/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


