---
title: "VectorLayerExtention.AddFeatures"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorLayerExtention. Aggiungi funzionalità usando una lista generica"
type: docs
weight: 10
url: /it/net/aspose.gis.geotools.extensions/vectorlayerextention/addfeatures/
---
## AddFeatures&lt;T&gt;(this VectorLayer, List&lt;T&gt;) {#addfeatures_1}

Aggiungi Feature usando una lista generica.

```csharp
public static void AddFeatures<T>(this VectorLayer layer, List<T> featuresData)
    where T : new()
```

| Parametro | Descrizione |
| --- | --- |
| T | Il tipo generico. |
| livello | Il livello da aggiungere. |
| featuresData | Dati di input. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)

---

## AddFeatures(this VectorLayer, IEnumerable&lt;IGeometry&gt;) {#addfeatures}

Aggiungi Feature usando una lista generica.

```csharp
public static void AddFeatures(this VectorLayer layer, IEnumerable<IGeometry> geometries)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| livello | VectorLayer | Il livello da aggiungere. |
| geometrie | IEnumerable`1 | Geometrie di input. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)


