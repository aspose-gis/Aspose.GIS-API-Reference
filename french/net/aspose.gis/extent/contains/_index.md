---
title: "Extent.Contains"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Extent. Détermine si cette étendue contient une coordonnée définie par les arguments"
type: docs
weight: 120
url: /fr/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Détermine si cette étendue contient une coordonnée définie par les arguments.

```csharp
public bool Contains(double x, double y)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| x | Double | X de la coordonnée. |
| y | Double | Y de la coordonnée. |

### Valeur de retour

Valeur indiquant si la coordonnée se trouve à l'intérieur de la boîte englobante.

## Remarques

Les coordonnées situées sur les limites de cet [`Extent`](../) sont considérées comme contenues par cet [`Extent`](../).

### Voir aussi

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Détermine si cette étendue contient l'argument.

```csharp
public bool Contains(Extent extent)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| étendue | Étendue | Un autre extent. |

### Valeur de retour

Valeur indiquant si cette étendue contient l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de cet extent et de l'argument ne sont tous deux pas `null` et ne sont pas égaux. |

## Remarques

Les coordonnées situées sur les limites de cet [`Extent`](../) sont considérées comme contenues par cet [`Extent`](../). Pour cette raison, les étendues égales sont considérées comme se contenant mutuellement.

### Voir aussi

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Détermine si cette étendue contient l'argument.

```csharp
public bool Contains(IGeometry geometry)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| géométrie | IGeometry | Une géométrie pour tester la contenance. |

### Valeur de retour

Valeur indiquant si cette étendue contient l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de cet extent et de l'argument ne sont tous deux pas `null` et ne sont pas égaux. |

## Remarques

Les coordonnées situées sur les limites de cet [`Extent`](../) sont considérées comme contenues par cet [`Extent`](../).

### Voir aussi

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


