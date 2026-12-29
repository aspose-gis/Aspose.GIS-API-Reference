---
title: "Geometry.ToLinearGeometry"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la tolérance par défaut"
type: docs
weight: 400
url: /fr/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut.

```csharp
public IGeometry ToLinearGeometry()
```

### Valeur de retour

Une géométrie qui ne possède aucune géométrie de courbe. C’est l’équivalent de [`ToLinearGeometry`](../../igeometry/tolineargeometry/) avec la `tolerance` par défaut. La `tolerance` par défaut est définie par [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de cette géométrie :  Pour un SRS projeté, la tolérance est de 0,001 mètres (dans les unités du SRS)  Pour un SRS géographique, la tolérance est de `1e-5` degrés (dans les unités du SRS)  Pour un SRS inconnu, la tolérance est de `1e-5`  Pour plus de détails sur les transformations appliquées, consultez la spécification de [`ToLinearGeometry`](../../igeometry/tolineargeometry/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| tolérance | Double | La `tolerance` à utiliser. Le résultat est garanti d’être inférieur à `tolerance` de la géométrie courbe, sauf si le nombre de points nécessaire pour linéariser la géométrie dépasse le maximum par quadrant, actuellement égal à 10000 points. |

### Valeur de retour

Une géométrie qui ne possède aucune géométrie de courbe. Les transformations suivantes sont appliquées : les CircularStrings sont linéarisés (transformés en LineStrings avec la *tolerance* spécifiée) les CompoundCurves sont joints en `LineString`s les CurvePolygons sont transformés en Polygons les MultiCurves sont transformés en MultiLineStrings les MultiSurfaces sont transformés en MultiPolygons  En conséquence, [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) de la géométrie de sortie est `false`.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` est inférieur ou égal à `0`. |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


