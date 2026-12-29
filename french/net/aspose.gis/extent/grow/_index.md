---
title: "Extent.Grow"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Extent. Étend cette étendue afin qu'elle inclue l'argument"
type: docs
weight: 160
url: /fr/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Agrandit cette étendue afin qu'elle inclue l'argument.

```csharp
public void Grow(Extent extent)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| étendue | Étendue | Autre étendue. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de cet extent et de l'argument ne sont tous deux pas `null` et ne sont pas égaux. |

## Remarques

Si le [`SpatialReferenceSystem`](../spatialreferencesystem/) de ce SRS est `null`, il est alors mis à jour avec le SRS de l'argument.

### Voir aussi

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Agrandit cette étendue afin qu'elle inclue le point spécifié.

```csharp
public void Grow(double x, double y)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| x | Double | Coordonnée X à inclure. |
| y | Double | Coordonnée Y à inclure. |

### Voir aussi

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


