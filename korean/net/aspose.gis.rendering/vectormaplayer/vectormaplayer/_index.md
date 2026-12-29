---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorMapLayer 생성자. 기본 Symbolizer로 새 인스턴스를 생성합니다"
type: docs
weight: 10
url: /ko/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

기본 심볼라이저를 사용하여 새 인스턴스를 생성합니다.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | 피처 시퀀스. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |

### 또 보기

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

기본 심볼라이저를 사용하여 새 인스턴스를 생성합니다.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | 피처 시퀀스. |
| 심볼라이저 | VectorSymbolizer | Symbolizer to use to render layer. If `null`, default symbolizer will be used. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |

### 또 보기

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

기본 심볼라이저를 사용하여 새 인스턴스를 생성합니다.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | 피처 시퀀스. |
| 심볼라이저 | VectorSymbolizer | Symbolizer to use to render layer. If `null`, default symbolizer will be used. |
| labeling | Labeling | 레이어의 피처에 라벨을 지정하기 위한 라벨링입니다. `null`인 경우 기본 [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/)이 사용됩니다. |
| defaultReferenceSystem | SpatialReferenceSystem | 소스 공간 참조( layer\sequence )가 없을 경우 값을 지정합니다. 기본값은 **null**입니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |

### 또 보기

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

기본 심볼라이저를 사용하여 새 인스턴스를 생성합니다.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 레이어 | VectorLayer | 벡터 레이어. |
| keepOpen | Boolean | `true`는 [`VectorMapLayer`](../) 객체가 해제된 후 레이어를 열어 둡니다; 그렇지 않으면 `false`. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

새 인스턴스를 생성합니다.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 레이어 | VectorLayer | 벡터 레이어. |
| 심볼라이저 | VectorSymbolizer | Symbolizer to use to render layer. If `null`, default symbolizer will be used. |
| keepOpen | Boolean | `true`는 [`VectorMapLayer`](../) 객체가 해제된 후 레이어를 열어 둡니다; 그렇지 않으면 `false`. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

새 인스턴스를 생성합니다.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 레이어 | VectorLayer | 벡터 레이어. |
| 심볼라이저 | VectorSymbolizer | Symbolizer to use to render layer. If `null`, default symbolizer will be used. |
| labeling | Labeling | 레이어의 피처에 라벨을 지정하기 위한 라벨링입니다. `null`인 경우 기본 [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/)이 사용됩니다. |
| keepOpen | Boolean | `true`는 [`VectorMapLayer`](../) 객체가 해제된 후 레이어를 열어 둡니다; 그렇지 않으면 `false`. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

새 인스턴스를 생성합니다.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 레이어 | VectorLayer | 벡터 레이어. |
| 심볼라이저 | VectorSymbolizer | Symbolizer to use to render layer. If `null`, default symbolizer will be used. |
| labeling | Labeling | 레이어의 피처에 라벨을 지정하기 위한 라벨링입니다. `null`인 경우 기본 [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/)이 사용됩니다. |
| defaultReferenceSystem | SpatialReferenceSystem | 소스 공간 참조( layer\sequence )가 없을 경우 값을 지정합니다. 기본값은 **null**입니다. |
| keepOpen | Boolean | `true`는 [`VectorMapLayer`](../) 객체가 해제된 후 레이어를 열어 둡니다; 그렇지 않으면 `false`. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


