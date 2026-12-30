---
title: "VectorLayerExtention.AddFeatures"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayerExtention-metoden. Lägg till funktioner med generisk lista"
type: docs
weight: 10
url: /sv/net/aspose.gis.geotools.extensions/vectorlayerextention/addfeatures/
---
## AddFeatures&lt;T&gt;(this VectorLayer, List&lt;T&gt;) {#addfeatures_1}

Lägg till funktioner med generisk lista.

```csharp
public static void AddFeatures<T>(this VectorLayer layer, List<T> featuresData)
    where T : new()
```

| Parameter | Beskrivning |
| --- | --- |
| T | Den generiska typen. |
| lager | Lagret att lägga till. |
| featuresData | Indata. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)

---

## AddFeatures(this VectorLayer, IEnumerable&lt;IGeometry&gt;) {#addfeatures}

Lägg till funktioner med generisk lista.

```csharp
public static void AddFeatures(this VectorLayer layer, IEnumerable<IGeometry> geometries)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| lager | VectorLayer | Lagret att lägga till. |
| geometrier | IEnumerable`1 | Indata-geometrier. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)


