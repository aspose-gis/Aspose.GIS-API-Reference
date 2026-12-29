---
title: "VectorLayerExtention.AddFeatures"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayerExtention 메서드. 일반 목록을 사용하여 피처를 추가."
type: docs
weight: 10
url: /ko/net/aspose.gis.geotools.extensions/vectorlayerextention/addfeatures/
---
## AddFeatures&lt;T&gt;(this VectorLayer, List&lt;T&gt;) {#addfeatures_1}

제네릭 리스트를 사용하여 피처를 추가합니다.

```csharp
public static void AddFeatures<T>(this VectorLayer layer, List<T> featuresData)
    where T : new()
```

| 매개변수 | 설명 |
| --- | --- |
| T | 일반 형식. |
| 레이어 | 추가할 레이어. |
| featuresData | 입력 데이터. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)

---

## AddFeatures(this VectorLayer, IEnumerable&lt;IGeometry&gt;) {#addfeatures}

제네릭 리스트를 사용하여 피처를 추가합니다.

```csharp
public static void AddFeatures(this VectorLayer layer, IEnumerable<IGeometry> geometries)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 레이어 | VectorLayer | 추가할 레이어. |
| 지오메트리 | IEnumerable`1 | 입력 지오메트리. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [VectorLayerExtention](../)
* namespace [Aspose.Gis.GeoTools.Extensions](../../vectorlayerextention/)
* assembly [Aspose.GIS](../../../)


