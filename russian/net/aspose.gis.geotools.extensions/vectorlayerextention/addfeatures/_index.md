---
title: "VectorLayerExtention.AddFeatures"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayerExtention. Добавить элементы с использованием обобщённого списка"
type: docs
weight: 10
url: /ru/net/aspose.gis.geotools.extensions/vectorlayerextention/addfeatures/
---
## AddFeatures&lt;T&gt;(this VectorLayer, List&lt;T&gt;) {#addfeatures_1}

Добавлять объекты с помощью обобщённого списка.

```csharp
public static void AddFeatures<T>(this VectorLayer layer, List<T> featuresData)
    where T : new()
```

| Параметр | Описание |
| --- | --- |
| T | Общий тип. |
| слой | Слой для добавления. |
| featuresData | Входные данные. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)

---

## AddFeatures(this VectorLayer, IEnumerable&lt;IGeometry&gt;) {#addfeatures}

Добавлять объекты с помощью обобщённого списка.

```csharp
public static void AddFeatures(this VectorLayer layer, IEnumerable<IGeometry> geometries)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| слой | VectorLayer | Слой для добавления. |
| геометрии | IEnumerable`1 | Входные геометрии. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)


