---
title: "Classe Projection"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.SpatialReferencing.Projection. Représente une méthode de projection avec des paramètres qui transforment la longitude et la latitude en x y"
type: docs
weight: 4690
url: /fr/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Représente une méthode de projection avec des paramètres, qui transforme (longitude, latitude) en (x, y).

```csharp
public class Projection : IdentifiableObject
```

## Propriétés

| Nom | Description |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Unité utilisée pour les paramètres angulaires. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Unité utilisée pour les paramètres linéaires. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Obtient une collection énumérable des noms des paramètres fournis à cette projection |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Obtient le paramètre avec le nom spécifié de cette projection. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | Détermine si deux projections sont équivalentes. Les projections équivalentes mappent (longitude, latitude) vers (x, y) de la même manière. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Obtient le paramètre avec le nom spécifié de cette projection. S'il n'existe aucun paramètre de ce type - renvoie `null`. |

### Voir aussi

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


