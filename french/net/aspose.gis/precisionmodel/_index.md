---
title: "Classe PrecisionModel"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.PrecisionModel. PrecisionModel spécifie un nombre de chiffres significatifs dans une coordonnée"
type: docs
weight: 3700
url: /fr/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` spécifie un nombre de chiffres significatifs dans une coordonnée.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Propriétés

| Nom | Description |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Renvoie un modèle de précision exact. Selon le modèle de précision exact, tous les chiffres d'une valeur double sont significatifs. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Obtient une valeur indiquant si ce modèle de précision est exact. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Obtient une valeur indiquant si ce modèle de précision effectue un arrondi. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Obtient le nombre de chiffres significatifs dans un modèle de précision s'il effectue un arrondi. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Renvoie un modèle de précision arrondi. Selon le modèle de précision arrondi, seul un nombre limité de chiffres est significatif. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Indique si l'objet actuel est égal à un autre objet du même type. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Indique si l'objet actuel est égal à un autre objet du même type. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Servir de fonction de hachage par défaut. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | Implémente l'opérateur ==. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | Implémente l'opérateur !=. |

## Remarques

Il existe deux types de PrecisionModel : Exact `PrecisionModel` (tous les chiffres sont significatifs) ;Rounded `PrecisionModel` (un certain nombre de chiffres sont significatifs). Un `PrecisionModel` peut être appliqué à [`VectorLayer`](../vectorlayer/) via [`DriverOptions`](../driveroptions/) afin d’arrondir les coordonnées lors de l’écriture ou de la lecture de géométries.

### Voir aussi

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


