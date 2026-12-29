---
title: "TopoJsonOptions.Transform"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété TopoJsonOptions. Spécifie l'objet de transformation à utiliser pour quantifier les coordonnées et delta‑encoder les arcs dans le TopoJSON de sortie."
type: docs
weight: 60
url: /fr/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Spécifie l'objet de transformation à utiliser pour quantifier les coordonnées et encoder en delta les arcs dans le TopoJSON de sortie.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Remarques

Il s'agit d'une option d'écriture - elle n'affecte pas la lecture. Cette option est mutuellement exclusive avec [`QuantizationNumber`](../quantizationnumber/) - une seule de ces deux options peut être non `null`. Si elle n'est pas `null`, les coordonnées du TopoJSON de sortie sont quantifiées et les arcs sont delta‑encodés avec l'objet de transformation spécifié. Consultez la spécification TopoJSON pour plus de détails sur l'objet de transformation. La valeur par défaut est `null`.

### Voir aussi

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


