---
title: "VectorLayer.Add"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 메서드. VectorLayers 드라이버가 지원하는 경우 레이어에 새 피처를 추가합니다."
type: docs
weight: 80
url: /ko/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

[`VectorLayer`](../)의 [`Driver`](../driver/)가 지원하는 경우 레이어에 새 피처를 추가합니다.

```csharp
public virtual void Add(Feature feature)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| feature | Feature | 추가할 피처. |

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 레이어가 읽기 전용인 경우 발생합니다. |

### 또 보기

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

[`VectorLayer`](../)의 [`Driver`](../driver/)가 지원하는 경우 지정된 스타일로 레이어에 새 피처를 추가합니다.

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| feature | Feature | 추가할 피처. |
| style | IFeatureStyle | 피처 스타일. 스타일이 없음을 나타내려면 `null`을 사용하십시오. |

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 레이어가 스타일을 지원하지 않거나 레이어가 읽기 전용인 경우 발생합니다. |
| InvalidOperationException | 편집 가능한 레이어가 스타일을 지원하지 않는 경우 발생합니다. |
| ArgumentException | 스타일이 드라이버 유형과 일치하지 않을 경우 발생합니다. |

### 또 보기

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


