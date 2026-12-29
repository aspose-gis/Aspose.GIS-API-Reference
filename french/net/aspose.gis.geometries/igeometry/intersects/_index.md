---
title: "IGeometry.Intersects"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Détermine si cette géométrie intersecte une étendue spécifiée"
type: docs
weight: 270
url: /fr/net/aspose.gis.geometries/igeometry/intersects/
---
## Intersects(Extent) {#intersects}

Détermine si cette géométrie intersecte une étendue spécifiée.

```csharp
public bool Intersects(Extent extent)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| étendue | Étendue | L'étendue. |

### Valeur de retour

`true` si cette géométrie intersecte l'étendue ; `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |

### Voir aussi

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Détermine si cette géométrie et une géométrie spécifiée intersectent.

```csharp
public bool Intersects(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie "spatialement intersecte" une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode est équivalente à:

```csharp
!this.Disjoint(other);
```

Ceci est la négation de [`Disjoint`](../disjoint/). Voir [`Disjoint`](../disjoint/) pour plus de détails.

### Voir aussi

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


