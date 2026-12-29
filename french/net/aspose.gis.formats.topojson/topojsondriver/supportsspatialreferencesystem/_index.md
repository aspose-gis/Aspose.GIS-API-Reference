---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode TopoJsonDriver. Détermine si le système de référence spatiale spécifié est pris en charge par le pilote"
type: docs
weight: 60
url: /fr/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Détermine si le système de référence spatiale spécifié est pris en charge par le pilote.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Valeur booléenne, indiquant si le système de référence spatiale spécifié est pris en charge par le pilote.

## Remarques

Pour TopoJSON, le seul système de référence spatiale pris en charge est 'null', car il n'existe aucun moyen de stocker les informations du système de référence spatiale dans un fichier TopoJSON et la spécification TopoJSON ne précise pas quel est le système de référence spatiale des géométries dans un fichier TopoJSON.

### Voir aussi

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


