---
title: "클래스 FeaturesSequence"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.FeaturesSequence 클래스. FeaturesSequence는 벡터 피처 집합을 나타냅니다."
type: docs
weight: 1660
url: /ko/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence`는 벡터 피처 집합을 나타냅니다.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## 속성

| 이름 | 설명 |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | 이 [`VectorLayer`](../vectorlayer/)의 피처에 대한 사용자 정의 속성 컬렉션을 가져옵니다. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | 이 피처 시퀀스의 공간 참조 시스템을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | 컬렉션을 순회하는 열거자를 반환합니다. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | 이 레이어의 공간 범위를 가져옵니다. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | 피처 시퀀스를 레이어에 저장합니다. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | 피처 시퀀스를 레이어에 저장합니다. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | 피처 시퀀스를 레이어에 저장합니다. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | 피처 시퀀스를 레이어에 저장합니다. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | 피처를 기하학 유형별로 분할합니다. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | 제공된 값과 같은 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | 제공된 값보다 큰 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | 제공된 값보다 크거나 같은 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | 범위에 따라 피처를 필터링합니다. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | 다른 피처 시퀀스의 모든 기하학의 합집합을 기준으로 피처를 필터링합니다. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | 제공된 기하학을 기준으로 피처를 필터링합니다. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | linq를 사용하여 선택 기준을 하나의 쿼리로 결합합니다. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | 제공된 값과 다른 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | null이 아닌 속성을 가진 피처를 선택합니다. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | null인 속성을 가진 피처를 선택합니다. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | 속성이 설정된 피처를 선택합니다. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | 제공된 값보다 작은 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | 제공된 값보다 작거나 같은 속성 값을 가진 피처를 선택합니다. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | 지정된 속성이 설정되지 않은 피처를 선택합니다. |

### 또 보기

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


