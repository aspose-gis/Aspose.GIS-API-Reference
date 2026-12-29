---
title: "IGeometry.Within"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Détermine si cette géométrie se trouve dans une étendue spécifiée"
type: docs
weight: 380
url: /fr/net/aspose.gis.geometries/igeometry/within/
---
## Within(Extent) {#within}

Détermine si cette géométrie se trouve dans une étendue spécifiée.

```csharp
public bool Within(Extent extent)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| étendue | Étendue | L'étendue. |

### Valeur de retour

`true` si cette géométrie est à l'intérieur de l'étendue ; `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |

### Voir aussi

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Détermine si cette géométrie se trouve dans une géométrie spécifiée.

```csharp
public bool Within(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie est « spatialement à l'intérieur » d'une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si une géométrie est à l'intérieur d'une autre selon la matrice d'intersection DE-9IM. Une géométrie est à l'intérieur d'une autre si cette dernière contient chaque point de la première et que les intérieurs des géométries s'intersectent. Cette méthode est équivalente à :

```csharp
this.Relate(other, "T*F**F***");
```

Voir la spécification OpenGIS Simple Features pour plus de détails sur DE-9IM et la relation « spatially within ».

### Voir aussi

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


