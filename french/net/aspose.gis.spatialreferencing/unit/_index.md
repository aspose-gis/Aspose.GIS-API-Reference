---
title: "Classe Unit"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.SpatialReferencing.Unit class. Représente l'unité de mesure"
type: docs
weight: 4740
url: /fr/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Représente l'unité de mesure.

```csharp
public class Unit : IdentifiableObject
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Créer une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Obtient l'Unité qui représente les degrés. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Obtient l'Unité qui représente les mètres. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Obtient l'Unité qui représente les radians. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Facteur vers le mètre, si c'est une unité de longueur, facteur vers le radian, si c'est une unité d'angle. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Convertit l'argument en unité, décrite par cette instance. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Convertit l'argument depuis l'unité, décrite par cette instance, vers les radians ou les mètres. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |

### Voir aussi

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


