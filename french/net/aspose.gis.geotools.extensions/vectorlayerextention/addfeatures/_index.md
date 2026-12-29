---
title: "VectorLayerExtention.AddFeatures"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayerExtention. Ajouter des Features à l'aide d'une liste générique"
type: docs
weight: 10
url: /fr/net/aspose.gis.geotools.extensions/vectorlayerextention/addfeatures/
---
## AddFeatures&lt;T&gt;(this VectorLayer, List&lt;T&gt;) {#addfeatures_1}

Ajouter des entités à l'aide d'une liste générique.

```csharp
public static void AddFeatures<T>(this VectorLayer layer, List<T> featuresData)
    where T : new()
```

| Paramètre | Description |
| --- | --- |
| T | Le type générique. |
| couche | La couche à ajouter. |
| featuresData | Données d'entrée. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)

---

## AddFeatures(this VectorLayer, IEnumerable&lt;IGeometry&gt;) {#addfeatures}

Ajouter des entités à l'aide d'une liste générique.

```csharp
public static void AddFeatures(this VectorLayer layer, IEnumerable<IGeometry> geometries)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| couche | VectorLayer | La couche à ajouter. |
| géométries | IEnumerable`1 | Géométries d'entrée. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)


