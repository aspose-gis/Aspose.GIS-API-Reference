---
title: "Classe Extent"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Extent. Une boîte englobante spatiale bidimensionnelle"
type: docs
weight: 1610
url: /fr/net/aspose.gis/extent/
---
## Extent class

Une boîte englobante spatiale bidimensionnelle.

```csharp
public class Extent : IEquatable<Extent>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Extent](extent/#constructor)() | Crée une nouvelle instance. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Crée une nouvelle instance. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Crée une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Centre de l'étendue. |
| [Height](../../aspose.gis/extent/height/) { get; } | Hauteur de l'étendue. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Détermine si ce `Extent` est valide. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) associé à cette étendue. Peut être `null` si [`SpatialReferenceSystem`](./spatialreferencesystem/) est inconnu. Utilisez [`GetTransformed`](./gettransformed/) afin de transformer l'étendue entre différents systèmes de référence spatiale. |
| [Width](../../aspose.gis/extent/width/) { get; } | Largeur de l'étendue. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | Valeur maximale de la coordonnée X. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | Valeur minimale de la coordonnée X. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Valeur maximale de la coordonnée Y. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Valeur minimale de la coordonnée Y. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Clone cette instance. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Détermine si cette étendue contient l'argument. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Détermine si cette étendue contient l'argument. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Détermine si cette étendue contient une coordonnée définie par les arguments. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Indique si l'objet actuel est égal à un autre objet du même type. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Détermine si l'objet spécifié est égal à l'objet actuel. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Servir de fonction de hachage par défaut. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Renvoie une nouvelle étendue dans le [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) spécifié qui contient cette étendue. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Agrandit cette étendue afin qu'elle inclue l'argument. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Agrandit cette étendue afin qu'elle inclue le point spécifié. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Agrandit cette étendue le long de l'axe X afin qu'elle inclue la valeur spécifiée. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Agrandit cette étendue le long de l'axe Y afin qu'elle inclue la valeur spécifiée. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Détermine si cette étendue intersecte l'argument. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Détermine si cette étendue intersecte l'argument. |
| [Normalize](../../aspose.gis/extent/normalize/)() | Échange [`XMin`](./xmin/) avec [`XMax`](./xmax/) si [`Width`](./width/) est négatif et [`YMin`](./ymin/) avec [`YMax`](./ymax/) si [`Height`](./height/) est négatif. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Convertit cette étendue en un polygone rectangulaire qui la représente. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| [operator ==](../../aspose.gis/extent/op_equality/) | Implémente l'opérateur '=='. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | Implémente l'opérateur '!='. |

### Voir aussi

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


