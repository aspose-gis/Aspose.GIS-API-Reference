---
title: "클래스 VectorMapLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.VectorMapLayer 클래스. 지도 내부의 벡터 레이어 데이터를 나타내는 레이어."
type: docs
weight: 4450
url: /ko/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

[`Map`](../map/) 내부의 레이어로, 벡터 레이어 데이터를 나타냅니다.

```csharp
public class VectorMapLayer : MapLayer
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | 기본 심볼라이저를 사용하여 새 인스턴스를 생성합니다. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | 기본 심볼라이저를 사용하여 새 인스턴스를 생성합니다. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | 기본 심볼라이저를 사용하여 새 인스턴스를 생성합니다. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | 새 인스턴스를 생성합니다. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | 기본 심볼라이저를 사용하여 새 인스턴스를 생성합니다. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | 새 인스턴스를 생성합니다. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | 이 `VectorMapLayer`가 나타내는 피처 시퀀스. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | 지도 레이어의 워프 옵션을 지정합니다. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | 레이어의 불투명도. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | 레이어의 피처를 렌더링하는 데 사용할 심볼라이저. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | 리소스를 해제합니다. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | 지정된 경로에 있는 Styled Layer Descriptor 파일에서 스타일을 가져옵니다. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | 지정된 경로에 있는 Styled Layer Descriptor 파일에서 스타일을 가져옵니다. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | 지정된 Styled Layer Descriptor 문자열에서 스타일을 가져옵니다. |

### 또 보기

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


