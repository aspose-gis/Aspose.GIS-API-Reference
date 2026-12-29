---
title: "VectorLayer.CopyAttributes"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 메서드. 다른 VectorLayer의 속성을 이 레이어에 복사합니다"
type: docs
weight: 110
url: /ko/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

다른 [`VectorLayer`](../)의 속성을 이 레이어에 복사합니다.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | 속성을 복사할 피처 시퀀스. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 입력 레이어가 `null`입니다. |

### 또 보기

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

다른 [`VectorLayer`](../)의 속성을 이 레이어에 복사합니다.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | 속성을 복사할 피처 시퀀스. |
| converter | IAttributesConverter | 속성을 하나씩 처리할 커스텀 [`IAttributesConverter`](../../iattributesconverter/) 인스턴스. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 입력 레이어가 `null`입니다. |

### 또 보기

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


