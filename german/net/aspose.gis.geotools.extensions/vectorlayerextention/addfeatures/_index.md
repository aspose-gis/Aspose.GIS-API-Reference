---
title: "VectorLayerExtention.AddFeatures"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayerExtention Methode. Features hinzufügen mit generischer Liste"
type: docs
weight: 10
url: /de/net/aspose.gis.geotools.extensions/vectorlayerextention/addfeatures/
---
## AddFeatures&lt;T&gt;(this VectorLayer, List&lt;T&gt;) {#addfeatures_1}

Features hinzufügen mit generischer Liste.

```csharp
public static void AddFeatures<T>(this VectorLayer layer, List<T> featuresData)
    where T : new()
```

| Parameter | Beschreibung |
| --- | --- |
| T | Der generische Typ. |
| Ebene | Der hinzuzufügende Layer. |
| featuresData | Eingabedaten. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)

---

## AddFeatures(this VectorLayer, IEnumerable&lt;IGeometry&gt;) {#addfeatures}

Features hinzufügen mit generischer Liste.

```csharp
public static void AddFeatures(this VectorLayer layer, IEnumerable<IGeometry> geometries)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ebene | VectorLayer | Der hinzuzufügende Layer. |
| Geometrien | IEnumerable`1 | Eingabegeometrien. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)


