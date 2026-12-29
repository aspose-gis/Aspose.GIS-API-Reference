---
title: "Map.Add"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Map 메서드. 기본 심볼라이저를 사용하여 VectorMapLayer를 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다."
type: docs
weight: 110
url: /ko/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

기본 심볼라이저를 사용하여 [`VectorMapLayer`](../../vectormaplayer/)를 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| layer | VectorLayer | `[`VectorMapLayer`](../../vectormaplayer/)`에 의해 표현되는 벡터 레이어입니다. |
| keepOpen | Boolean | `true`는 [`Map`](../) 객체가 해제된 후에도 벡터 레이어를 열어 둡니다; `false`는 레이어를 해제합니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

`[`VectorMapLayer`](../../vectormaplayer/)`를 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| layer | VectorLayer | `[`VectorMapLayer`](../../vectormaplayer/)`에 의해 표현되는 벡터 레이어입니다. |
| 심볼라이저 | VectorSymbolizer | 렌더링에 사용할 심볼라이저입니다. `null`인 경우 기본 심볼라이저가 사용됩니다. |
| keepOpen | Boolean | `true`는 [`Map`](../) 객체가 해제된 후에도 벡터 레이어를 열어 둡니다; `false`는 레이어를 해제합니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

`[`VectorMapLayer`](../../vectormaplayer/)`를 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| layer | VectorLayer | `[`VectorMapLayer`](../../vectormaplayer/)`에 의해 표현되는 벡터 레이어입니다. |
| 심볼라이저 | VectorSymbolizer | 렌더링에 사용할 심볼라이저입니다. `null`인 경우 기본 심볼라이저가 사용됩니다. |
| labeling | Labeling | 레이어의 피처에 라벨을 지정하기 위한 라벨링입니다. `null`인 경우 기본 [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/)이 사용됩니다. |
| keepOpen | Boolean | `true`는 [`Map`](../) 객체가 해제된 후 레이어를 열어 둡니다; 그렇지 않으면 `false`입니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

`[`VectorMapLayer`](../../vectormaplayer/)`를 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| layer | VectorLayer | `[`VectorMapLayer`](../../vectormaplayer/)`에 의해 표현되는 벡터 레이어입니다. |
| 심볼라이저 | VectorSymbolizer | 렌더링에 사용할 심볼라이저입니다. `null`인 경우 기본 심볼라이저가 사용됩니다. |
| labeling | Labeling | 레이어의 피처에 라벨을 지정하기 위한 라벨링입니다. `null`인 경우 기본 [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/)이 사용됩니다. |
| defaultReferenceSystem | SpatialReferenceSystem | 소스 공간 참조( layer\sequence )가 없을 경우 값을 지정합니다. 기본값은 **null**입니다. |
| keepOpen | Boolean | `true`는 [`Map`](../) 객체가 해제된 후 레이어를 열어 둡니다; 그렇지 않으면 `false`입니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

`[`VectorMapLayer`](../../vectormaplayer/)`를 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | `[`VectorMapLayer`](../../vectormaplayer/)`에 의해 표현되는 피처 시퀀스입니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 피처 시퀀스가 `null`입니다. |

### 또 보기

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

`[`VectorMapLayer`](../../vectormaplayer/)`를 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | `[`VectorMapLayer`](../../vectormaplayer/)`에 의해 표현되는 피처 시퀀스입니다. |
| 심볼라이저 | VectorSymbolizer | 렌더링에 사용할 심볼라이저입니다. `null`인 경우 기본 심볼라이저가 사용됩니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 피처 시퀀스가 `null`입니다. |

### 또 보기

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

`[`VectorMapLayer`](../../vectormaplayer/)`를 생성하고 지도에 추가합니다. 레이어는 추가 순서대로 렌더링됩니다.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | `[`VectorMapLayer`](../../vectormaplayer/)`에 의해 표현되는 피처 시퀀스입니다. |
| 심볼라이저 | VectorSymbolizer | 렌더링에 사용할 심볼라이저입니다. |
| labeling | Labeling | 레이어의 피처에 라벨을 지정하기 위한 라벨링입니다. `null`인 경우 [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/)이 사용됩니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 피처 시퀀스가 `null`입니다. |

### 또 보기

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

지도에 레이어를 추가합니다. 레이어는 추가 순서대로 렌더링됩니다.

```csharp
public void Add(MapLayer mapLayer)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| mapLayer | MapLayer | 추가될 레이어입니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |

### 또 보기

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

기본 컬러라이저를 사용하여 [`RasterMapLayer`](../../rastermaplayer/)를 생성하고 지도에 추가합니다.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| layer | RasterLayer | `[`RasterLayer`](../../../aspose.gis.raster/rasterlayer/)`에 의해 표현되는 벡터 레이어입니다. |
| 컬러라이저 | RasterColorizer | 렌더링에 사용할 컬러라이저입니다. `null`인 경우 기본 컬러라이저가 사용됩니다. |
| keepOpen | Boolean | `true`는 [`Map`](../) 객체가 해제된 후 래스터 레이어를 열어 둡니다; `false`는 레이어를 해제합니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


