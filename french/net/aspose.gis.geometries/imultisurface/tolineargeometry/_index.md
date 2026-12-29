---
title: "IMultiSurface.ToLinearGeometry"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IMultiSurface. Obtient une version approximative ou équivalente non courbe de cette géométrie en utilisant la tolérance par défaut"
type: docs
weight: 20
url: /fr/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Valeur de retour

Un [`IMultiPolygon`](../../imultipolygon/) qui approxime ou équivaut à ce [`IMultiSurface`](../). C'est l'équivalent de `ToLinearGeometry` avec la `tolerance` par défaut. La valeur de la `tolerance` par défaut dépend du [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de cette géométrie :  Pour les SRS projetés, la tolérance est de 0,001 mètres (dans les unités du SRS)  Pour les SRS géographiques, la tolérance est de `1e-5` degrés (dans les unités du SRS)  Pour les SRS inconnus, la tolérance est de `1e-5`  Pour plus de détails sur les transformations appliquées, consultez la spécification `ToLinearGeometry`.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| tolérance | Double | La `tolerance` à utiliser. Le résultat est garanti d'être inférieur à `tolerance` de la géométrie courbe, sauf si le nombre de points nécessaires pour linéariser la géométrie dépasse le maximum par quadrant, actuellement égal à 10000 points. |

### Valeur de retour

A [`IMultiPolygon`](../../imultipolygon/) qui approximatif ou équivalent à ce [`IMultiSurface`](../) : si cet objet est lui‑même un [`IMultiPolygon`](../../imultipolygon/) le résultat est équivalent à cet objet. Si cet objet n’est pas un [`IMultiPolygon`](../../imultipolygon/) – toutes les surfaces sont linéarisées et un nouveau `IMultiPolygon` est créé

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` est inférieur ou égal à `0`. |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)


