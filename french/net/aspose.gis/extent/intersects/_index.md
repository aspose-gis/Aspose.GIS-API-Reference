---
title: "Extent.Intersects"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Extent. Détermine si cet extent intersecte l'argument"
type: docs
weight: 190
url: /fr/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Détermine si cette étendue intersecte l'argument.

```csharp
public bool Intersects(Extent extent)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| étendue | Étendue | Un autre extent. |

### Valeur de retour

Valeur, indiquant si cet extent intersecte l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de cet extent et de l'argument ne sont tous deux pas `null` et ne sont pas égaux. |

### Voir aussi

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Détermine si cette étendue intersecte l'argument.

```csharp
public bool Intersects(IGeometry geometry)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| géométrie | IGeometry | Une géométrie à tester pour l'intersection |

### Valeur de retour

Valeur, indiquant si cet extent intersecte l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de cet extent et de l'argument ne sont tous deux pas `null` et ne sont pas égaux. |

### Voir aussi

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


