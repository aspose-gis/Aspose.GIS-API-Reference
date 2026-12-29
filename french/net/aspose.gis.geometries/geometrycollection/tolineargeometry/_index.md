---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode GeometryCollection. Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la tolérance par défaut"
type: docs
weight: 220
url: /fr/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Valeur de retour

Une géométrie qui ne possède aucune géométrie courbe. C'est l'équivalent de [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) avec la `tolerance` par défaut. La valeur de la `tolerance` par défaut dépend du [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de cette géométrie :  Pour un SRS projeté, la tolérance est de 0,001 mètres (dans les unités du SRS)  Pour un SRS géographique, la tolérance est de `1e-5` degrés (dans les unités du SRS)  Pour un SRS inconnu, la tolérance est de `1e-5`  Pour plus de détails sur les transformations appliquées, consultez la spécification de [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| tolérance | Double | La `tolerance` à utiliser. Le résultat est garanti inférieur à `tolerance` de la géométrie courbe. |

### Valeur de retour

Une géométrie qui ne possède aucune géométrie courbe. Les transformations suivantes sont appliquées : les CircularStrings sont linéarisés (transformés en LineStrings avec la *tolerance* spécifiée) les CompoundCurves sont fusionnés en `LineString`s les CurvePolygons sont transformés en Polygons les MultiCurves sont transformés en MultiCurves les MultiSurfaces sont transformés en MultiPolygons  En conséquence, [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) de la géométrie de sortie est `false`.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` est inférieur ou égal à `0`. |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


