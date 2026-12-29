---
title: "Geometry.AsText"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Traduit cette géométrie en sa représentation WellKnown Text"
type: docs
weight: 130
url: /fr/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Convertit cette géométrie en sa représentation Well-Known Text.

```csharp
public string AsText()
```

### Valeur de retour

Représentation Well-Known Text de cette géométrie.

## Remarques

La sortie de cette méthode est dans la variante Iso WKT. Le format numérique par défaut est [`General`](../../../aspose.gis/numericformat/general/) (avec une précision de "0").

### Voir aussi

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Convertit cette géométrie en sa représentation Well-Known Text.

```csharp
public string AsText(WktVariant variant)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| variante | WktVariant | Variante Well-Known Text à utiliser. |

### Valeur de retour

Représentation Well-Known Text de cette géométrie.

### Exceptions

| exception | condition |
| --- | --- |
| NotSupportedException | La géométrie ne peut pas être représentée dans la variante WKT demandée. Cela se produit actuellement lorsque [`HasCurveGeometry`](../hascurvegeometry/) de la géométrie est `true` et que la variante WKT est SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* n'est pas un [`WktVariant`](../../wktvariant/) valide. |

## Remarques

Le format numérique par défaut est [`General`](../../../aspose.gis/numericformat/general/) (avec une précision de "0").

### Voir aussi

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Convertit cette géométrie en sa représentation Well-Known Text.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| variante | WktVariant | Variante Well-Known Text à utiliser. |
| format | NumericFormat | Format de coordonnées pour la conversion en chaîne. Voir le [`NumericFormat`](../../../aspose.gis/numericformat/) pour l'obtenir. |

### Valeur de retour

Représentation Well-Known Text de cette géométrie.

### Exceptions

| exception | condition |
| --- | --- |
| NotSupportedException | La géométrie ne peut pas être représentée dans la variante WKT demandée. Cela se produit actuellement lorsque [`HasCurveGeometry`](../hascurvegeometry/) de la géométrie est `true` et que la variante WKT est SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* n'est pas un [`WktVariant`](../../wktvariant/) valide. |

### Voir aussi

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


