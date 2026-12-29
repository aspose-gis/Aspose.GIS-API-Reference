---
title: "Feature 클래스"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Feature 클래스. 기하와 사용자 정의 속성으로 구성된 지리적 피처"
type: docs
weight: 1620
url: /ko/net/aspose.gis/feature/
---
## Feature class

지오메트리와 사용자 정의 속성으로 구성된 지리적 피처.

```csharp
public class Feature
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | 피처의 기하를 가져오거나 설정합니다. `null`일 수 없으며, 누락된 기하를 나타내려면 [`Null`](../../aspose.gis.geometries/geometry/null/)을 사용하십시오. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | 다른 피처에서 속성 값을 복사합니다. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | 속성 값을 가져옵니다. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | 속성 값을 가져옵니다. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | 속성 값을 가져오거나, 값이 설정되지 않았거나 `null`인 경우 [`DefaultValue`](../featureattribute/defaultvalue/)를 반환합니다. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | 속성 값을 가져오거나, 값이 설정되지 않았거나 `null`인 경우 [`DefaultValue`](../featureattribute/defaultvalue/)를 반환합니다. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | 속성 값을 가져오거나, 값이 설정되지 않았거나 `null`인 경우 [`DefaultValue`](../featureattribute/defaultvalue/)를 반환합니다. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | 모든 속성의 값을 배열로 반환합니다. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | 모든 속성의 값을 배열로 반환합니다. 추가 메모리 할당을 피하려면 [`GetValues`](./getvalues/) 메서드 사용을 고려하십시오. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | 속성 시퀀스의 값을 리스트로 가져옵니다. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | 지정된 속성이 명시적으로 `null` 값으로 설정되었는지 확인합니다. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | 이 피처에 속성 값이 설정되어 있는지 확인합니다. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | 속성의 새 값을 설정합니다. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | 속성 값을 `null`로 설정합니다. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | 모든 속성에 대한 새 값을 설정합니다. 한 번에 값을 설정하려면 [`CopyValues`](./copyvalues/) 메서드 사용을 고려하십시오. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | 이 피처에서 속성 값을 제거합니다. |

### 또 보기

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


