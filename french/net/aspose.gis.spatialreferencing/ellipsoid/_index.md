---
title: "Classe Ellipsoid"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.SpatialReferencing.Ellipsoid. Ellipsoid représente un ellipsoïde qui approxime la Terre"
type: docs
weight: 4520
url: /fr/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

Ellipsoid représente un ellipsoïde, qui approxime la Terre.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Crée un nouvel Ellipsoid. |

## Propriétés

| Nom | Description |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Ellipsoïde Airy. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | Ellipsoïde GRS 1980. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | Ellipsoïde WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | Ellipsoïde WGS 84. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Aplatissement inverse de l'ellipsoïde. 0 si c'est une sphère. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Détecte si cet ellipsoïde est une sphère. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Détecte si l'ellipsoïde est valide : son axe semi‑majeur est supérieur à 0 et l'aplatissement inverse est positif ou égal à 0. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Axe semi‑majeur de l'ellipsoïde. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Axe semi‑mineur de l'ellipsoïde. Égal à l'axe semi‑majeur si c'est une sphère. |

## Méthodes

| Nom | Description |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | Détermine si deux ellipsoïdes sont équivalents. Si l'ellipsoïde A est équivalent à l'ellipsoïde B, alors ils ont le même axe semi‑majeur et le même aplatissement inverse. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | Détermine si deux ellipsoïdes sont équivalents. Si l'ellipsoïde A est équivalent à l'ellipsoïde B, alors ils ont le même axe semi‑majeur et le même aplatissement inverse. |

### Voir aussi

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


