---
title: "IMultiCurve.ToLinearGeometry"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IMultiCurve. Obtient une version approximative ou équivalente non courbe de cette géométrie en utilisant la tolérance par défaut"
type: docs
weight: 20
url: /fr/net/aspose.gis.geometries/imulticurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Valeur de retour

Un [`IMultiLineString`](../../imultilinestring/) qui approxime ou équivaut à ce [`IMultiCurve`](../). C’est l’équivalent de `ToLinearGeometry` avec la `tolerance` par défaut. La valeur de la `tolerance` par défaut dépend du [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de cette géométrie :  Pour un SRS projeté, la tolérance est de 0,001 mètres (dans les unités du SRS)  Pour un SRS géographique, la tolérance est de `1e-5` degrés (dans les unités du SRS)  Pour un SRS inconnu, la tolérance est de `1e-5`  Pour plus de détails sur les transformations appliquées, reportez‑vous à la spécification `ToLinearGeometry`.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| tolérance | Double | La `tolerance` à utiliser. Le résultat est garanti d'être inférieur à `tolerance` de la géométrie courbe, sauf si le nombre de points nécessaires pour linéariser la géométrie dépasse le maximum par quadrant, actuellement égal à 10000 points. |

### Valeur de retour

Un [`IMultiLineString`](../../imultilinestring/) qui approxime ou équivaut à ce [`IMultiCurve`](../) : si cet objet est lui‑même un [`IMultiLineString`](../../imultilinestring/) le résultat est équivalent à cet objet. Si cet objet n'est pas un [`IMultiLineString`](../../imultilinestring/) – toutes les courbes sont linéarisées et un nouveau `IMultiLineString` est créé

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` est inférieur ou égal à `0`. |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)


