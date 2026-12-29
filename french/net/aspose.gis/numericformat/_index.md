---
title: "Classe NumericFormat"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.NumericFormat. NumericFormat est utilisé pour formater les types numériques courants en texte"
type: docs
weight: 3440
url: /fr/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` est utilisé pour formater les types numériques courants en texte.

```csharp
public abstract class NumericFormat
```

## Propriétés

| Nom | Description |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Convertit et tente de garantir qu'une valeur numérique convertie en chaîne soit à nouveau analysée en la même valeur numérique. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Convertit un nombre en texte à point fixe sans notation scientifique. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Convertit un nombre dans la notation la plus compacte, soit à point fixe, soit scientifique, selon le type du nombre et la présence d'un spécificateur de précision. Recommandé à l'utilisation. |

## Remarques

Il existe trois types de `NumericFormat` : General – notation à point fixe ou scientifique. Un certain nombre de chiffres sont significatifs. RoundTrip – notation à point fixe ou scientifique. Le nombre maximal de chiffres est significatif. Flat – notation à point fixe. Un certain nombre de chiffres sont significatifs.  Un `NumericFormat` peut être affecté à [`IGeometry`](../../aspose.gis.geometries/igeometry/) via [`AsText`](../../aspose.gis.geometries/igeometry/astext/) afin de spécifier le format numérique lors de la conversion de la géométrie en sa représentation Well‑Known Text (WKT).

### Voir aussi

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


