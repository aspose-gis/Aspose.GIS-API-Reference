---
title: "IGeometry.AsBinary"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Convertit cette géométrie en sa représentation WellKnown Binary"
type: docs
weight: 100
url: /fr/net/aspose.gis.geometries/igeometry/asbinary/
---
## AsBinary() {#asbinary}

Convertit cette géométrie en sa représentation Well-Known Binary.

```csharp
public byte[] AsBinary()
```

### Valeur de retour

Représentation Well-Known Binary de cette géométrie.

## Remarques

La sortie de cette méthode est dans la variante Iso WKB.

### Voir aussi

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Convertit cette géométrie en sa représentation Well-Known Binary.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| variante | WkbVariant | Variante Well-Known Binary à utiliser. |

### Valeur de retour

Représentation Well-Known Binary de cette géométrie.

### Exceptions

| exception | condition |
| --- | --- |
| NotSupportedException | Geometry ne peut pas être représentée dans la variante WKB demandée. Actuellement, cela se produit lorsque [`HasCurveGeometry`](../hascurvegeometry/) de la géométrie est `true` et que la variante WKB est SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variante* n'est pas une valide [`WkbVariant`](../../wkbvariant/). |

### Voir aussi

* enum [WkbVariant](../../wkbvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


