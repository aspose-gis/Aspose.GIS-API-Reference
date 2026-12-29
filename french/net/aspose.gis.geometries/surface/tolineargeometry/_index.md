---
title: "Surface.ToLinearGeometry"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Surface. Obtient une version approximative ou équivalente non courbe de cette géométrie en utilisant la tolérance par défaut"
type: docs
weight: 40
url: /fr/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut.

```csharp
public IPolygon ToLinearGeometry()
```

### Valeur de retour

Un [`IPolygon`](../../ipolygon/) qui approxime ou équivaut à cet `ISurface`. C'est l'équivalent de [`ToLinearGeometry`](../../isurface/tolineargeometry/) avec la `tolerance` par défaut. La valeur de la `tolerance` par défaut dépend du [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de cette géométrie :  Pour un SRS projeté, la tolérance est de 0,001 mètres (dans les unités du SRS)  Pour un SRS géographique, la tolérance est de `1e-5` degrés (dans les unités du SRS)  Pour un SRS inconnu, la tolérance est de `1e-5`  Pour plus de détails sur les transformations appliquées, consultez la spécification de [`ToLinearGeometry`](../../isurface/tolineargeometry/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| tolérance | Double | La `tolerance` à utiliser. Le résultat est garanti d'être inférieur à `tolerance` de la géométrie courbe, sauf si le nombre de points nécessaires pour linéariser la géométrie dépasse le maximum par quadrant, actuellement égal à 10000 points. |

### Valeur de retour

Un [`IPolygon`](../../ipolygon/) qui approxime ou équivaut à cet `ISurface` :  Si cet objet est lui-même un [`IPolygon`](../../ipolygon/), le résultat est équivalent à cet objet. Si cet objet n'est pas un [`IPolygon`](../../ipolygon/), il est linéarisé et un [`IPolygon`](../../ipolygon/) est créé.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` est inférieur ou égal à `0`. |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)


