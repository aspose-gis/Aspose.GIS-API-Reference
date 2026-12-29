---
title: "Geometry.FromText"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Crée une géométrie à partir de sa représentation WellKnown Text."
type: docs
weight: 480
url: /fr/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Crée une géométrie à partir de sa représentation Well-Known Text.

```csharp
public static IGeometry FromText(string wkt)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| wkt | String | Représentation Well-Known Text d'une géométrie. |

### Valeur de retour

Une géométrie représentée par l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est nul. |
| NotSupportedException | L'argument représente une géométrie d'un type non pris en charge. |
| FormatException | L'argument n'est pas un Well-Known Text valide. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Crée une géométrie à partir de sa représentation Well-Known Text.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| wkt | String | Représentation Well-Known Text d'une géométrie. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale à attribuer à la géométrie. |

### Valeur de retour

Une géométrie représentée par l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est nul. |
| NotSupportedException | L'argument représente une géométrie d'un type non pris en charge. |
| FormatException | L'argument n'est pas un Well-Known Text valide. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


