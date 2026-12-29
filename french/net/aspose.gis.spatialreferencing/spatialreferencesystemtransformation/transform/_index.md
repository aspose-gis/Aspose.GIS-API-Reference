---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystemTransformation. Transforme la géométrie du système de référence spatiale source vers le système de référence spatiale cible"
type: docs
weight: 40
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Transforme la géométrie du système de référence spatiale source vers le système de référence spatiale cible.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| géométrie | IGeometry | Géométrie à transformer. |

### Valeur de retour

Nouvelle géométrie dans le système de référence spatiale cible.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | La géométrie est `null`. |
| ArgumentException | Les géométries [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) ne sont pas `null` et ne sont pas équivalentes à [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | Échec de la transformation. |

### Voir aussi

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


