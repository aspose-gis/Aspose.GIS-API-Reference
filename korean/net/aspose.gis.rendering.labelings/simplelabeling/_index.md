---
title: "클래스 SimpleLabeling"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling 클래스. 간단한 레이블링은 모든 피처에 레이블을 배치합니다."
type: docs
weight: 4150
url: /ko/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

간단한 라벨링은 모든 피처에 라벨을 배치합니다.

```csharp
public class SimpleLabeling : Labeling
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | `SimpleLabeling` 클래스의 새 인스턴스를 초기화합니다. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | `SimpleLabeling` 클래스의 새 인스턴스를 초기화합니다. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | `SimpleLabeling` 클래스의 새 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | 피처를 처리하기 전에 이 레이블링을 구성하는 데 사용되는 콜백입니다. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | 텍스트 색상을 결정합니다. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | 텍스트를 렌더링하는 데 사용할 글꼴 패밀리입니다. 기본값은 시스템에 따라 달라집니다. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | 텍스트 크기. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | 텍스트에 적용할 스타일. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | 레이블링을 위해 수정된 피처 기하학으로 대체할 수 있는 방법을 제공합니다. 이 콜백은 [`FeatureBasedConfiguration`](./featurebasedconfiguration/) 이후 처음 호출됩니다. 기본값은 `null`(피처 기하학을 그대로 사용)입니다. |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | 텍스트 주변의 halo(스트로크) 색상. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | 텍스트 주변의 halo(스트로크) 크기. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | 레이블의 소스로 사용할 속성 이름입니다. [`LabelExpression`](./labelexpression/)이 설정된 경우 무시됩니다. 렌더링 전에 [`LabelAttribute`](./labelattribute/) 또는 [`LabelExpression`](./labelexpression/) 중 하나를 설정해야 하며, 그렇지 않으면 InvalidOperationException이 발생합니다. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | 레이블 텍스트를 사용자 정의하고 형식화할 수 있는 방법을 제공합니다. 설정된 경우 [`LabelAttribute`](./labelattribute/)을 재정의합니다. 렌더링 전에 [`LabelAttribute`](./labelattribute/) 또는 [`LabelExpression`](./labelexpression/) 중 하나를 설정해야 하며, 그렇지 않으면 InvalidOperationException이 발생합니다. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | 다중 파트 기하학에 대한 렌더링 동작을 지정합니다. 기본값은 All입니다. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | 레이블 배치는 레이블이 피처의 기하학에 상대적으로 어떻게 배치되는지를 지정합니다. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | 다른 레이블과 겹치는 경우 이 레이블의 우선 순위를 나타냅니다. 우선 순위가 낮은 레이블은 렌더링되지 않습니다. 기본값은 1000입니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | 이 인스턴스를 복제합니다. |

### 또 보기

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


