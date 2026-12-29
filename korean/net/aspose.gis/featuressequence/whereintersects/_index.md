---
title: "FeaturesSequence.WhereIntersects"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FeaturesSequence 메서드. 다른 피처 시퀀스의 모든 지오메트리 합집합을 기준으로 피처를 필터링합니다."
type: docs
weight: 100
url: /ko/net/aspose.gis/featuressequence/whereintersects/
---
## WhereIntersects(FeaturesSequence) {#whereintersects_1}

다른 피처 시퀀스의 모든 기하학의 합집합을 기준으로 피처를 필터링합니다.

```csharp
public FeaturesSequence WhereIntersects(FeaturesSequence sequence)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 시퀀스 | FeaturesSequence | 다른 피처 시퀀스. |

### 반환 값

다른 피처 시퀀스의 모든 지오메트리 합집합과 교차하는 피처.

### 또 보기

* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## WhereIntersects(IGeometry) {#whereintersects_2}

제공된 기하학을 기준으로 피처를 필터링합니다.

```csharp
public virtual FeaturesSequence WhereIntersects(IGeometry geometry)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 지오메트리 | IGeometry | 필터 지오메트리. |

### 반환 값

제공된 기하학과 교차하는 피처들.

### 또 보기

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## WhereIntersects(Extent) {#whereintersects}

범위에 따라 피처를 필터링합니다.

```csharp
public virtual FeaturesSequence WhereIntersects(Extent extent)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| extent | Extent | 필터 범위. |

### 반환 값

제공된 기하학과 교차하는 피처들.

### 또 보기

* class [Extent](../../extent/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


