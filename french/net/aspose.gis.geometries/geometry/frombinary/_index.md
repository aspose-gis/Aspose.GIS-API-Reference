---
title: "Geometry.FromBinary"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Crée une géométrie à partir de sa représentation WellKnown Binary"
type: docs
weight: 470
url: /fr/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Crée une géométrie à partir de sa représentation Well-Known Binary.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| wkb | Byte[] | Représentation Well-Known Binary d’une géométrie. |

### Valeur de retour

Une géométrie représentée par l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est nul. |
| NotSupportedException | L'argument représente une géométrie d'un type non pris en charge. |
| FormatException | L’argument n’est pas un Well-Known Binary valide. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Crée une géométrie à partir de sa représentation Well-Known Binary.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| wkb | Byte[] | Représentation Well-Known Binary d’une géométrie. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale à attribuer à la géométrie. |

### Valeur de retour

Une géométrie représentée par l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est nul. |
| NotSupportedException | L'argument représente une géométrie d'un type non pris en charge. |
| FormatException | L’argument n’est pas un Well-Known Binary valide. |

## Remarques

S’il y a des octets supplémentaires après la géométrie, une exception FormatException est levée.

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


