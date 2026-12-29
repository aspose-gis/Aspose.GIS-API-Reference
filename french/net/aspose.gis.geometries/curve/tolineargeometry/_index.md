---
title: "Curve.ToLinearGeometry"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Curve méthode. Obtient une version approximative ou équivalente non courbe de cette géométrie en utilisant la tolérance par défaut"
type: docs
weight: 70
url: /fr/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut.

```csharp
public ILineString ToLinearGeometry()
```

### Valeur de retour

Un [`ILineString`](../../ilinestring/) qui approxime ou équivaut à cette courbe. C’est l’équivalent de [`ToLinearGeometry`](../../icurve/tolineargeometry/) avec la `tolerance` par défaut. La valeur de la `tolerance` par défaut dépend du [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) de cette géométrie :  Pour un SRS projeté, la tolérance est de 0,001 mètres (dans les unités du SRS)  Pour un SRS géographique, la tolérance est de `1e-5` degrés (dans les unités du SRS)  Pour un SRS inconnu, la tolérance est de `1e-5`  Pour plus de détails sur les transformations appliquées, reportez‑vous à la spécification de [`ToLinearGeometry`](../../icurve/tolineargeometry/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| tolérance | Double | La `tolerance` à utiliser. Le résultat est garanti d'être inférieur à `tolerance` de la géométrie courbe, sauf si le nombre de points nécessaires pour linéariser la géométrie dépasse le maximum par quadrant, actuellement égal à 10000 points. |

### Valeur de retour

Un [`ILineString`](../../ilinestring/) qui approxime ou équivaut à cette courbe :  Si cet objet est lui‑même un [`ILineString`](../../ilinestring/), le résultat est équivalent à cet objet. Si cet objet est un [`ICircularString`](../../icircularstring/), le résultat est la chaîne circulaire linéarisée avec la *tolerance* spécifiée. Si cet objet est un [`ICompoundCurve`](../../icompoundcurve/), toutes les courbes qu’il contient sont linéarisées puis jointes en un [`ILineString`](../../ilinestring/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` est inférieur ou égal à `0`. |
| InvalidOperationException | Cette géométrie est invalide d'une telle manière que l'opération ne peut pas être terminée. |

### Voir aussi

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


