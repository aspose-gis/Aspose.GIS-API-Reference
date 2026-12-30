---
title: "VectorLayerExtention.AddFeatures"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayerExtention. Añadir características usando lista genérica"
type: docs
weight: 10
url: /es/net/aspose.gis.geotools.extensions/vectorlayerextention/addfeatures/
---
## AddFeatures&lt;T&gt;(this VectorLayer, List&lt;T&gt;) {#addfeatures_1}

Agregar características usando una lista genérica.

```csharp
public static void AddFeatures<T>(this VectorLayer layer, List<T> featuresData)
    where T : new()
```

| Parámetro | Descripción |
| --- | --- |
| T | El Tipo Genérico. |
| capa | La capa a añadir. |
| featuresData | Datos de entrada. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)

---

## AddFeatures(this VectorLayer, IEnumerable&lt;IGeometry&gt;) {#addfeatures}

Agregar características usando una lista genérica.

```csharp
public static void AddFeatures(this VectorLayer layer, IEnumerable<IGeometry> geometries)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| capa | VectorLayer | La capa a añadir. |
| geometrías | IEnumerable`1 | Geometrías de entrada. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)


