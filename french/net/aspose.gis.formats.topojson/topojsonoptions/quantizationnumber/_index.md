---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété TopoJsonOptions. Spécifie le nombre de quantification à utiliser pour quantifier les coordonnées et delta‑encoder les arcs dans le TopoJSON de sortie."
type: docs
weight: 50
url: /fr/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Spécifie le nombre de quantification à utiliser pour quantifier les coordonnées et encoder en delta les arcs dans le TopoJSON de sortie.

```csharp
public int? QuantizationNumber { get; set; }
```

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | L'argument est inférieur à deux. |

## Remarques

Il s'agit d'une option d'écriture - elle n'affecte pas la lecture. Cette option est mutuellement exclusive avec [`Transform`](../transform/) - une seule de ces deux options peut être non `null`. Si elle n'est pas `null`, les coordonnées du TopoJSON de sortie sont quantifiées et les arcs sont delta‑encodés avec le nombre de quantification spécifié. Le nombre de quantification détermine le nombre maximal de valeurs exprimables par dimension dans les coordonnées quantifiées résultantes ; généralement une puissance de dix est choisie. La valeur par défaut est `null`.

### Voir aussi

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


